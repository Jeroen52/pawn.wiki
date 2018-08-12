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