This document describes the method I used for migrating the OpenBSD CVS src repository to Git. I did try other methods, but only the successful method used, 'cvs2git', it is discussed here. The migration process was run on an OpenBSD 6.7 (amd64) VM with 2 Processors, 40 GB HDD and 4 GB RAM.

## COMMON SETUP
Refs:
  [OpenBSD - Anonymous CVS](https://www.openbsd.org/anoncvs.html)<br/>
  [OpenBSD - FAQ - Building the System from Source](https://www.openbsd.org/faq/faq5.html)<br/>
  [https://github.com/mhagger/cvs2svn](https://github.com/mhagger/cvs2svn)<br/>
  [https://wiki.php.net/vcs/cvs2svnconversion](https://wiki.php.net/vcs/cvs2svnconversion)<br/>
  [Discussion - Problem with excluding tags/branches from import](https://users.cvs2svn.tigris.narkive.com/K10b97F4/problem-with-excluding-tags-branches-from-import)<br/>
  [Migration steps SourceForge CVS to GitHub](https://www.lawinegevaar.nl/firebird/cvs_migration.html)<br/>
  [A process that I used to migrate a big CVS repository to Git](https://quorten.github.io/quorten-blog1/blog/2019/02/14/cvs-to-git-process)<br/>

### Add some required packages
```shell
doas pkg_add reposync
doas pkg_add subversion
doas pkg_add cvs2svn            [version cvs2svn-2.4.0p0]
doas pkg_add git
doas pkg_add git-svn
```

### Overwrite installed CVS2SVN with modified version
The most recent verion of [CVS2SVN](https://github.com/rbm01/cvs2svn) on the web has many changes and improvements over the OpenBSD package version. In addition, I have made a number of modifications so that you can use the external-blob-generator, which will now expand most keywords. The result is that the conversion of the OpenBSD CVS src repository to Git now takes approximately 4.5 hours rather than 12+ hours using the cvs extractor. The resulting Git repository is complete with all history and is as near as possible to the CVS version. Because of these changes, after installing the package version, we now replace most of it with the latest, modified, version.
```shell
cd /tmp
git clone --branch OPENBSD https://github.com/rbm01/cvs2svn.git
doas chown -R root:wheel cvs2svn
cd /usr/local/lib/python2.7/site-packages
doas mv cvs2svn_lib cvs2svn_lib.ORIG
doas mv cvs2svn_rcsparse cvs2svn_rcsparse.ORIG
doas mv /tmp/cvs2svn/cvs2svn_lib .
doas mv /tmp/cvs2svn/cvs2svn_rcsparse .
doas cp -pr /usr/local/share/examples/cvs2svn /usr/local/share/examples/cvs2svn.ORIG
doas rm /usr/local/share/examples/cvs2svn/*-example.options
doas mv /tmp/cvs2svn/*-example.options /usr/local/share/examples/cvs2svn
doas rm -rf /tmp/cvs2svn
```

**NOTE:**
To view cvs2git or cvs2svn manual on OpenBSD:
```shell
cvs2git --man | mandoc | less
```

### Import a local copy of the OpenBSD CVS repository 'src'
```shell
doas useradd cvs
doas install -d -o cvs /home/cvs /var/db/reposync
doas su -m cvs -c "reposync -s src rsync://anoncvs.au.openbsd.org/cvs/ /home/cvs"
```
**NOTE**: Re-run the 'reposync' command to re-synchronise the local CVS repo

### Generate an authors.txt file from the CVS repo
The contents of this file can be edited into the "author_transforms={" section of the cvs2git options file.
```shell
find /home/cvs/src -name '*,v' -print0 | xargs -0 rlog \
  | sed -nr "s/^date:.* author: ([^;]+).*/    '\1' : '\1 <\1@>',/p" \
  | sort -u > ~/authors.txt
```

-------------------------------------------------------------

## CVS to Git migration with [cvs2git](https://linux.die.net/man/1/cvs2git) using option ExternalBlobGenerator
[With cvs2git.options value "ctx.revision_collector=ExternalBlobGenerator()"]

**NOTES:**
  1. Pass#4 of the cvs2git step, is more than 10x faster (~ 3600 sec) than the default version "ctx.revision_collector=GitRevisionCollector()", using CVSRevisionReader (~ 39800 sec). Total time for the cvs2git step is 11500 sec compared to 47800 sec.
  2. cvs2git produces two very large files, blob.dat and dump.dat. In some circumstances this can result in filling the local HDD, so I have suggested copying the files to a remote machine. I also suggest compressing them to .gz files.
  3. If the two .dat files have been moved to another machine, this in turn means that when the 'git fast-import' command is run, they have to be streamed from the remote host. At this point care needs to be taken if ssh is used in this process because if ssh has been overridden by a shell function that inserts extra terminal control characters, those characters will confuse the 'git fast-import' command. Therefore the full path to the /usr/bin/ssh binary is used. A simple test to check this situation is:
       $ ssh -T 192.168.9.1 cat /dev/null | od -t x1
       0000000   1b  5d  30  3b  07
       0000005
       $
       $ /usr/bin/ssh -T 192.168.9.1 cat /dev/null | od -t x1
       $
  4. The final Git repository has some conversion artifacts, in particular
     concerning keyword expansion. However, there is a few code differences,
     e.g. comparing a OPENBSD_6_7_BASE CVS checkout against the corresponding
     Git version, we get a number of errors, worst may be:
       diff -r -I CVS -I \.git -I \$.*\$ src/gnu/usr.bin/cvs/doc/cvs.ps src_git/gnu/usr.bin/cvs/doc/cvs.ps
  5. There is a mention of the CVS keyword expansion problem by the cvs2svn/cvs2git author mhagger in [cvs2svn changes 'date' string in source codes](https://stackoverflow.com/questions/45199649/cvs2svn-changes-date-string-in-source-codes)

#### STEP 1: Setup
```shell
mkdir ~/src-to-git
cd ~/src-to-git
cp /usr/local/share/examples/cvs2svn/cvs2git-example.options cvs2git+authors.options
```

#### STEP 2: Edit copy of cvs2git.options according to the diffs below
```shell
vi cvs2git+authors.options
```

#### STEP 3: Start the CVS to Git conversion
**NOTE:** Runtime about 160 minutes
```shell
cvs2git --options=$(pwd)/cvs2git+authors.options \
    --encoding=utf_8 \
    --encoding=latin1 \
    --encoding=ascii \
    --fallback-encoding=ascii > cvs2git.log.0 2>&1 &
```

#### NOTE: If you need to restart the conversion from a particular pass "PASS"
```shell
cvs2git --help-passes           # get list of pass names
cvs2git -p PASS: --options=$(pwd)/cvs2git+authors.options \
    --encoding=utf_8 \
    --encoding=latin1 \
    --encoding=ascii \
    --fallback-encoding=ascii >> cvs2git.log.0 2>&1 &
```

#### Gzip git-blob.dat and git-dump.dat OR copy to a remote machine.
```shell
cd cvs2git-tmp
gzip -v *
cd ..
# OR
scp -pr cvs2git-tmp remote-host:/g/cvs2git-dat-files
```

#### STEP 4: Create an empty, bare Git repository
```shell
mkdir obsd-src.git
cd obsd-src.git
git init --bare
```

#### STEP 5: Import the git-blob.dat and git-dump.dat files into Git
**NOTE:** Runtime about 40 minutes
```shell
zcat ../cvs2git-tmp/git-blob.dat.gz ../cvs2git-tmp/git-dump.dat.gz \
  | git fast-import
```

#### OR Stream git-blob.dat and git-dump.dat back from the remote machine:
```shell
/usr/bin/ssh remote-host \
  cat /g/cvs2svn-dat-files/git-blob.dat /g/cvs2svn-dat-files/git-dump.dat \
  | git fast-import
```

#### STEP 6: Copy this new bare repo, then tidy up branches and tags, then push to Github:
```shell
cd ..
cp -pr obsd-src.git obsd-src-copy.git
cd obsd-src-copy.git
```

#### All the following steps must be run in a bare repository, so run a check.
```shell
if git rev-parse --is-bare-repository | grep -q '^false$'; then
  echo "ERROR: This script must be run in a bare repository" 1>&2
  exit 1
fi
```

#### Delete all branches and tags except "master", "OPENBSD_\*" and "netbsd_\*"
This matches the [OpenBSD CVS on Web](https://cvsweb.openbsd.org/) pages where only "OPENBSD_\*" and "netbsd_\*" are displayable.
```shell
git for-each-ref --format='%(refname:short)' refs/heads/ \
    | grep -v -e ^master -e ^OPENBSD_[0-9]_[0-9] -e ^netbsd_ | while read j; do
  echo git branch -D $j
done | sh -x

git for-each-ref --format='%(refname:short)' refs/tags/ \
    | grep -v -e ^master -e ^OPENBSD_[0-9]_[0-9] -e ^netbsd_ | while read j; do
  echo git tag -d $j
done | sh -x
```

#### Correct position of tags in commit graph
Now look for tags that appear to be at the head of a stub branch and with a comment:
  "This commit was manufactured by cvs2git to create tag 'OPENBSD_\d_\d_BASE'."

Determine the parent of this tag commit and then search for another child commit of this parent with comment:
  "This commit was manufactured by cvs2git to create branch 'OPENBSD_\d_\d'."

Now move the tag onto the commit we just found.

```shell
# Create a temporary file containing the rev-list because "git rev-list" is slow
git_rev_list_file=$(mktemp -p /tmp git-rev-list-all-XXXXXX)
git rev-list --children --all > $git_rev_list_file
# The list created by "git rev-list --children --all" will be of the form:
#   rev [child1] [child2] ...
#   rev [child1] [child2] ...

git for-each-ref --format='%(objectname) %(refname:short)' refs/tags/ \
    | while read hash tag; do
  if git log -n1 --format="format:%s" "$tag" \
    | egrep -q "This commit was manufactured by (cvs2git|cvs2svn) to create tag 'OPENBSD_[0-9]_[0-9]_BASE'\."
  then
    # Test if the current tag has any child commits
    if [ $(grep ^$hash $git_rev_list_file | wc -w) -eq 1 ]; then
      # No child commits, so get the parent of this tag commit
      parentHash=$(git log -n1 --format="format:%P" "$tag")

      # Now check each child commit of "parentHash" to see if it comment is:
      #   "This commit was manufactured by cvs2git to create branch ..."
      set -- $(sed -n "s/^$parentHash //p" $git_rev_list_file)
      while [ $# -ge 1 ]; do
        childHash=$1
        shift
        if git log -n1 --format="format:%s" $childHash \
            | egrep -q "This commit was manufactured by (cvs2git|cvs2svn) to create branch '${tag%_BASE}'\."
        then
          echo git tag --force \"$tag\" $childHash
        fi
      done
    fi
  fi
done | sh -x
rm $git_rev_list_file
```

#### STEP 7: (Optional) Use git filter-repo to prune empty commits
```shell
git filter-repo --force --prune-empty auto
```

#### STEP 8: Create a Github repository, set the remote and push the repo:
```shell
git remote add origin https://github.com/rbm01/OpenBSD-src.git
git push -u origin --all
```

#### Push the tags:
```shell
git push origin $(git tag -l)
```

#### STEP 9: Resync the local CVS copy and update the remote Git repo
1. Rerun the 'reposync' command to re-synchronise the local CVS repo
2. There is no facility to use cvs2git to update a repository, instead it is necessary to regenerate a fresh repository.
3. Once the fresh repository has been completed, force it to update Github with:
```shell
git remote add origin https://github.com/rbm01/OpenBSD-src.git
git push origin --mirror --force
```

-------------------------------------------------------------

### EDITS TO cvs2git.options for migrating OpenBSD CVS repo to Git.
**The displayed changes do not include the information spliced in from "~/authors.txt".**

```
obsd67_64bit> diff -u /usr/local/share/examples/cvs2svn/cvs2git-example.options cvs2git+authors.options
--- /usr/local/share/examples/cvs2svn/cvs2git-example.options   Thu Sep 17 14:33:50 2020
+++ cvs2git+authors.options     Sat Sep 26 13:09:49 2020
@@ -101,6 +101,7 @@
 from cvs2svn_lib.symbol_transform import RegexpSymbolTransform
 from cvs2svn_lib.symbol_transform import IgnoreSymbolTransform
 from cvs2svn_lib.symbol_transform import NormalizePathsSymbolTransform
+from cvs2svn_lib.symbol_transform import BranchOnlyTransform
 from cvs2svn_lib.property_setters import AutoPropsPropertySetter
 from cvs2svn_lib.property_setters import ConditionalPropertySetter
 from cvs2svn_lib.property_setters import cvs_file_is_binary
@@ -133,7 +134,7 @@
 # This first alternative is much slower but is better tested and has a
 # chance of working with CVSNT repositories.  It invokes CVS or RCS to
 # reconstuct the contents of CVS file revisions:
-ctx.revision_collector = GitRevisionCollector(
+#ctx.revision_collector = GitRevisionCollector(
     # The following option specifies how the revision contents of the
     # RCS files should be read.
     #
@@ -157,22 +158,22 @@
     #
     # Uncomment one of the two following lines:
     #RCSRevisionReader(co_executable=r'co'),
-    CVSRevisionReader(cvs_executable=r'cvs'),
+    #CVSRevisionReader(cvs_executable=r'cvs'),

     # The file in which to write the git-fast-import stream that
     # contains the file revision contents.  If None, it will be
     # written to a temporary file then streamed to stdout in
     # OutputPass:
-    blob_filename=os.path.join(ctx.tmpdir, 'git-blob.dat'),
-    )
+    #blob_filename=os.path.join(ctx.tmpdir, 'git-blob.dat'),
+    #)
 # This second alternative is vastly faster than the version above.  It
 # uses an external Python program to reconstruct the contents of CVS
 # file revisions and write it to the specified file.  If blob_filename
 # is None, the blobs will be written to a temporary file then streamed
 # to stdout in OutputPass:
-#ctx.revision_collector = ExternalBlobGenerator(
-#    blob_filename=os.path.join(ctx.tmpdir, 'git-blob.dat'),
-#    )
+ctx.revision_collector = ExternalBlobGenerator(
+    blob_filename=os.path.join(ctx.tmpdir, 'git-blob.dat'),
+    )

 # cvs2git doesn't need a revision reader because OutputPass only
 # refers to blobs that were output during CollectRevsPass, so leave
@@ -341,7 +342,7 @@
     # To exclude all vendor branches (branches that had "cvs import"s
     # on them but no other kinds of commits), uncomment the following
     # line:
-    #ExcludeVendorBranchRule(),
+    ExcludeVendorBranchRule(),

     # Usually you want this rule, to convert unambiguous symbols
     # (symbols that were only ever used as tags or only ever used as
@@ -456,11 +457,11 @@
     ExecutablePropertySetter(),

     # The following causes keywords to be untouched in binary files and
-    # collapsed in all text to be committed:
+    # expanded in all text to be committed:
     ConditionalPropertySetter(
         cvs_file_is_binary, KeywordHandlingPropertySetter('untouched'),
         ),
-    KeywordHandlingPropertySetter('collapsed'),
+    KeywordHandlingPropertySetter('expanded'),

     ])
 ctx.revision_property_setters.extend([
@@ -506,7 +507,7 @@
 # files, change the following option to True, and the attic version of
 # the file will be written to a subdirectory called "Attic" in the
 # output repository:
-ctx.retain_conflicting_attic_files = False
+ctx.retain_conflicting_attic_files = True

 # CVS uses unix login names as author names whereas git requires
 # author names to be of the form "foo <bar>".  The default is to set
@@ -568,7 +569,7 @@
     # The filesystem path to the part of the CVS repository (*not* a
     # CVS working copy) that should be converted.  This may be a
     # subdirectory (i.e., a module) within a larger CVS repository.
-    r'test-data/main-cvsrepos',
+    r'/home/cvs/src',

     # A list of symbol transformations that can be used to rename
     # symbols in this project.
@@ -583,6 +584,9 @@
         # branches correctly.  The argument is a Python-style regular
         # expression that has to match the *whole* CVS symbol name:
         #IgnoreSymbolTransform(r'nightly-build-tag-.*')
+        # RBM: For explanation of the following, see:
+        #  https://users.cvs2svn.tigris.narkive.com/K10b97F4/problem-with-excluding-tags-branches-from-import
+        BranchOnlyTransform(IgnoreSymbolTransform(r'netbsd_1_1|powerpc_1')),

         # RegexpSymbolTransforms transform symbols textually using a
         # regular expression.  The first argument is a Python regular
```