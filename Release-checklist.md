- make sure the branch is **master**
- update revela versions in **Cargo.lock** and **third_party/move/tools/revela/Cargo.toml**
```
diff --git a/Cargo.lock b/Cargo.lock
index 600791fb95..187581e06e 100644
--- a/Cargo.lock
+++ b/Cargo.lock
@@ -13709,7 +13709,7 @@ dependencies = [

 [[package]]
 name = "revela"
-version = "1.0.0-rc3"
+version = "1.0.0-rc4"
 dependencies = [
  "anyhow",
  "aptos-framework",
diff --git a/third_party/move/tools/revela/Cargo.toml b/third_party/move/tools/revela/Cargo.toml
index 0b0ffa2999..2ffd1a120c 100644
--- a/third_party/move/tools/revela/Cargo.toml
+++ b/third_party/move/tools/revela/Cargo.toml
@@ -1,6 +1,6 @@
 [package]
 name = "revela"
-version = "1.0.0-rc3"
+version = "1.0.0-rc4"
 authors = ["Verichains"]
 description = "Decompile Move bytecode files (.mv files)"
 license = "Apache-2.0"
```
- git tag v1.0.0-rc4
- git push origin master
- git push --tags