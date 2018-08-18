1. Update the version variables in [source/compiler/CMakeLists.txt](https://github.com/pawn-lang/compiler/blob/master/source/compiler/CMakeLists.txt)

  ```cmake
  set(VERSION_MAJOR 3)
  set(VERSION_MINOR 10)
  set(VERSION_BUILD 8)
  ```

2. Commit the updated CMakeLists.txt

  ```
  git add source/compiler/CMakeLists.txt
  git commit -m v3.10.8
  ```

3. Create an annotated tag with the new version number, for example:

  ```
  git tag v3.10.8 -m v3.10.8
  ```

  Annotated tags are better because `git describe` uses them by default to display the current version, e.g. `v3.10.8-33-g2f04b12` (it ignores non-annotated tags unless told otherwise).

4. Push everything to GitHub

  ```
  git push origin master --tags
  ```

5. Merge master back into dev

  ```
  git checkout dev
  git merge master
  git push origin master
  ```

6. Wait for Travis CI and AppVeyor to finish building and uploading archives with binaries to GitHub

   Both of them will create a draft release with uploads attached, most likely it will be two different drafts so you will have to delete one of them and assign your new release tag to the other one.

   If something goes wrong and Travis CI or AppVeyor can't build/upload a binary package, you can build it manually. On Linux and macOS run `make package`, on Windows build the PACKAGE project in Visual Studio (right-click on it, then click Build).

7. Add release description - list of noticeable changes, e.g. which bugs have been fixed and what new features have been added (preferably with references to corresponding issues if they exist)