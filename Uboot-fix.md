1. download khadas [fenix](https://github.com/khadas/fenix)
2. set the environment with,
```
uboot 2017
linux 6.10
```
the rest won't be useful so choose as you wish
3. make the uboot image *(from the root of the fenix repo)*
```shell
make uboot-image
```
4. you can stop after all the repositories have been downloaded and then patch uboot by applying [this](https://gist.github.com/EstAK/b4ed29ef3aeb7a9742fdbe55643ea3b0) patch to the uboot repo in `fenix/build/u-boot`
5. then you can proceed with the build *(from the root of the fenix repo)*
```shell
make uboot-image
```
# make it yourself
this is a temporary fix and **not** a permanent solution

as shown in the gist,
```diff
diff --git a/common/bootm.c b/common/bootm.c
index 1bc426b45f..edfa912040 100644
--- a/common/bootm.c
+++ b/common/bootm.c
@@ -903,6 +903,7 @@ static const void *boot_get_kernel(cmd_tbl_t *cmdtp, int flag, int argc,
 					      &fit_uname_config,
 					      &fit_uname_kernel);
 
+    img_addr = (ulong)0x600000;
 	bootstage_mark(BOOTSTAGE_ID_CHECK_MAGIC);
 
 	/* check image type, for FIT images get FIT kernel node */
```
we hard code the address at which the zephyr image will be loaded at key points in the uboot boot process. If you want to load the image at **different location** change all the occurences of `0x600000` *(this address corresponds to `$pxefile_addr_r`)*

do the same in `/common/image.c` 
```diff
diff --git a/common/image.c b/common/image.c
index 4518a8f960..abce661c06 100644
--- a/common/image.c
+++ b/common/image.c
@@ -883,6 +883,8 @@ ulong genimg_get_kernel_addr(char * const img_addr)
  */
 int genimg_get_format(const void *img_addr)
 {
+    img_addr = (void*)0x600000;
+    printf("hey the image is at -> %p\n", img_addr);
 #if defined(CONFIG_IMAGE_FORMAT_LEGACY)
 	const image_header_t *hdr;
```