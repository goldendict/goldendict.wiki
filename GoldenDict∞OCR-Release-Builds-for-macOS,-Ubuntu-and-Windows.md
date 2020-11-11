General questions should be asked on the [official GoldenDict forum](http://goldendict.org/forum/) or [github Issues(for ocr)](https://github.com/nonwill/goldendict/issues?q=is%3Aissue).

[![BvhzOP.gif](https://s3.ax1x.com/2020/11/12/BvhzOP.gif)](https://imgchr.com/i/BvhzOP)

## **++OCR 2.1-2A16**

Date: ***10 November 2020*** 

* [macOS 64-bit: Qt 5.9.9, no 32-bit support, no PPC support, OS X 10.13 High Sierra or later recommended](https://github.com/nonwill/nwDeployed/releases/download/GoldenDict%2B%2BOCR_2A16_20201111/GoldenDict-macOS-10.13.6-x64-20201109.dmg)
* [Linux 64-bit: Qt 5.12.8, Portable build (gz), Ubuntu-20.04 x64 or later recommended](https://github.com/nonwill/nwDeployed/releases/download/GoldenDict%2B%2BOCR_2A16_20201111/GoldenDict-OCR-ubuntu-20.04-x64-20201105.tar.gz)  
* [Windows 64-bit: Qt 5.9.9, msvc2019, Portable build (bz2), Windows 7 sp1 x64 or later recommended](https://github.com/nonwill/nwDeployed/releases/download/GoldenDict%2B%2BOCR_2A16_20201111/GoldenDict-Qt-5.9.9-msvc-16.7.6-x64.tar.bz2)  
* [Windows 32-bit: Qt 5.9.9, mingw32-gcc10, Portable build (bz2), Windows 7 sp1 or later recommended](https://github.com/nonwill/nwDeployed/releases/download/GoldenDict%2B%2BOCR_2A16_20201111/GoldenDict-Qt-5.9.9-mingw-gcc10-x86.tar.bz2)  
* [Windows 32-bit: Qt 4.8.7, msvc2019, Portable build (bz2), Windows 7 sp1 or later recommended](https://github.com/nonwill/nwDeployed/releases/download/GoldenDict%2B%2BOCR_2A16_20201111/GoldenDict-Qt-4.8.7-msvc-16.7.6-x86.tar.bz2)  

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations, includes QT libs. Except that VC redist [x64](https://aka.ms/vs/16/release/vc_redist.x64.exe) or [x86](https://aka.ms/vs/16/release/vc_redist.x86.exe) is required by [msvc2019](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads) version and should be installed first.  
Optional: If you need to support all/other ocr languages, extra/full language-pack of the ocr-engine is needed and the data-path which ocr-engine used to load language data should be reset to your language-pack dir --- download and Install/unpack OCR libraries, open GoldenDIct's **Preference** dialog and swich to the page of **OCR Popup**, select an OCR-Engine  and set the data path by clicking the button next to the Engines' List, then select module language(s) for the engine: 
>**Nicomsoft** OCR Full (84 MB)  [x64](https://github.com/nonwill/nwDeployed/releases/download/GoldenDict%2B%2BOCR_2A16_20201111/ns_ocr_x64.7z) or [x86](https://github.com/nonwill/nwDeployed/releases/download/GoldenDict%2B%2BOCR_2A16_20201111/ns_ocr_x86.7z) \ [**tessdata fast**](https://github.com/nonwill/nwDeployed/releases/download/GoldenDict%2B%2BOCR_2A16_20201111/tessdata_fast.7z) (273 MB)  
>Nicomsoft OCR is only supported by Windows version.

Most interesting changes (different from official), please refer to: [Early-Repo](https://github.com/nonwill/goldendict/commits/master) and [Readme](https://nonwill.github.io/post/goldendict/)
 