Welcome to the slang wiki!

# How to build slang v0.17.5 custom for NVIDIA Falcor with VS2019
* STEP 1. git clone https://github.com/shader-slang/slang.git -b "v0.17.5"
  * https://github.com/shader-slang/slang/tree/v0.17.5
  * https://github.com/msgfx/slang/tree/v0.17.5_falcor_vs2019
* STEP 2. git submodule update --init
* STEP 3. set SLANG_TAG_VERSION to "v0.17.5" in slang-tag-version.h
* STEP 4. copy premake5 alpha16 to slang\external\slang-binaries\premake\premake-5.0.0-alpha13\bin\windows-x64
  * https://premake.github.io/download
* STEP 5. rewrite premake5.lua in flags {} to staticruntime "On"
  * https://github.com/premake/premake-core/wiki/staticruntime
* STEP 6. premake.bat vs2019
* STEP 7. coppy nvapi R440 to slang-0.17.5/external/nvapi
* STEP 8. devenv slang.sln
* STEP 9. retarget to latest Windows SDK (Windows SDK 19042.928)
* STEP 10. change warning level from W4 to W3 on slang.vcxproj for avoid C2220
  * https://docs.microsoft.com/en-us/cpp/error-messages/compiler-errors-1/compiler-error-c2220?view=msvc-160
* STEP 11. build release
* STEP 12. copy build files to packman-repo\chk\slang\v0.17.5-windows-x64-release