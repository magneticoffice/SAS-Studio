# SAS Studio

**SAS Studio v3.2.1** · Small-angle X-ray and neutron scattering analysis with SasView models.

**Updated 2027-01-02:** new window interface (LabWeb beta 2.7) with corrections to file import and export, autosave, and the Stop button. Work autosaved by the former interface is not shown in the new one, but project files saved with "Export project" can be imported. The manuals still show the former interface. The former version remains in the commit history.

## Quick start

1. Choose [SAS_Studio_en.html](SAS_Studio_en.html) for English or [SAS_Studio_zh.html](SAS_Studio_zh.html) for Traditional Chinese. On GitHub, select **Download raw file**. You can also use **Code → Download ZIP** and extract the archive.
2. Open the downloaded HTML file in Chrome or Edge on a desktop computer. The program runs locally without installation.
3. Import one or more data files and check the Q unit, or load the example.
4. Read the Guinier, Kratky and Porod diagnosis.
5. Choose the model and structure factor, enter the scattering length densities and fit.
6. Run sequential fits for a series, then save or export.

Both files contain the same application with different default languages. Check the radiation type and the scattering length densities before fitting. Automatic diagnosis only proposes candidate models. Models are translated from SasView/sasmodels (BSD-3-Clause); the notices are kept in the HTML files.

User manual: [PDF](SAS_User_Manual_EN.pdf) · [Word](SAS_User_Manual_EN.docx)

## 繁體中文

**2027-01-02 更新**：改為新的視窗介面（LabWeb beta 2.7），並修正檔案匯入與匯出、自動存檔及停止按鈕的問題。舊介面自動存檔的內容不會出現在新介面；用「匯出專案」存下的專案檔可以匯入。使用手冊仍是舊介面的畫面。舊版保留在版本紀錄（commit history）中。

分析 SAXS 與 SANS 數據：自動診斷、SasView 模型擬合（含粒徑分布、結構因子與解析度）、多組數據序列擬合、3D 示意圖與報告。

下載 [SAS_Studio_zh.html](SAS_Studio_zh.html) 後，以桌面版 Chrome 或 Edge 直接開啟即可使用，不需安裝。也可以選擇 **Code → Download ZIP**，解壓縮後開啟 HTML。擬合前請先確認輻射種類與散射長度密度。自動診斷只提供候選模型。模型源自 SasView/sasmodels（BSD-3-Clause），授權聲明保留在 HTML 檔內。

使用手冊：[PDF](SAS_%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8A_%E4%B8%AD%E6%96%87.pdf) · [Word](SAS_%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8A_%E4%B8%AD%E6%96%87.docx)

## Authors

Chun-Chuen Yang（楊仲準）  
Magnetic and Energy Materials Laboratory, Department of Physics, National Central University, Taiwan  
國立中央大學物理學系 磁性與能源材料實驗室

[線上版 Online version](https://sites.google.com/view/magneticenergylab/%E5%85%AC%E7%94%A8%E7%A8%8B%E5%BC%8F/%E5%B0%8F%E8%A7%92%E5%BA%A6%E7%B9%9E%E5%B0%84%E5%88%86%E6%9E%90) · [實驗室網站 Laboratory website](https://sites.google.com/view/magneticenergylab/)

## Acknowledgements

Supported by the National Science and Technology Council (NSTC), Taiwan, including grant NSTC 115-2112-M-008-019.

本程式之開發感謝國家科學及技術委員會（NSTC）卓越領航研究計畫「溶劑脫附輔助有序化奈米孔洞骨架結構：機制與性能提升」及專題研究計畫「高熵尖晶石氧化物之基礎物性、AI 輔助 EXAFS 局域結構分析與磁場調控電池應用研究」（計畫編號：NSTC 115-2112-M-008-019）之支持。
