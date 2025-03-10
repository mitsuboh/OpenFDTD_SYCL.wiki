# OpenFDTDのSYCLによるオフロード
このレポジトリでは、池井が2023年と2024年にHPC研究会で発表した手法[1][2]を用いて開発したOpenFDTDのSYCL版のプログラムを公開しています。対象として用いたOpenFDTDは"https://ss023804.stars.ne.jp/OpenFDTD/index.html" に公開されているVersion 4.2.3 (2025/02/01)です。また、SYCLのコンパイラは、インテルのIntel(R) oneAPI DPC++/C++ Compiler 2025.0.4 を用いました。オリジナルの計算部分ofd.exe(またはofd)のソースコードのあるsolのディレクトリをsol_syclにコピーして、こちらにSYCLプログラムを追加しています。また、includeディレクトリにもofd_dpcpp.hを追加して、その他ofd.h, finc.h とofd_prototype.hに変更（追加）を加えています。


[1]:池井満, "FDTD法電磁界シミュミレータのSYCLによるGPUオフロードの検討", 情報処理学会研究会報告, 2023-HPC-188, 15, p. 1-9, 2023-03-09,ISSN,2188-8841

[2]:池井満, "OpenFDTDのSYCL によるGPUオフロードの検討", 情報処理学会研究会報告, 2023-HPC-192, 33, p. 1-7, 2023-11-28,ISSN,2188-8841

====

This repository contains the SYCL version of the OpenFDTD program developed using the methods presented by Ikei at the HPC Research Group in 2023 and 2024 [1][2]. The OpenFDTD used as the target is Version 4.2.3 (2025/02/01), which is publicly available at "https://ss023804.stars.ne.jp/OpenFDTD/index.html". The SYCL compiler used is Intel's Intel(R) oneAPI DPC++/C++ Compiler 2025.0.4. The original calculation part's source codes which make ofd.exe (or ofd), located in the sol directory, are copied to sol_sycl, where the SYCL modifications are added. Additionally, ofd_dpcpp.h is added to the include directory, and other modifications (additions) are made to ofd.h, finc.h, and ofd_prototype.h.

[1]: Mitsuru Ikei, "Examination of GPU Offloading for the FDTD Electromagnetic Field Simulator Using SYCL," IPSJ SIG Technical Report, 2023-HPC-188, 15, pp. 1-9, 2023-03-09, ISSN 2188-8841

[2]: Mitsuru Ikei, "Examination of GPU Offloading for OpenFDTD Using SYCL," IPSJ SIG Technical Report, 2023-HPC-192, 33, pp. 1-7, 2023-11-28, ISSN 2188-8841