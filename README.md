# How to Run Python in an Open Excel Workbook (EASY) | Combine Excel & Python
Enhance your Excel capabilities by harnessing the power of Python through this xlwings tutorial. Here, I will demonstrate how to execute Python scripts within an open Excel workbook.

With xlwings, you can tap into Python's extensive scientific libraries (such as NumPy, Pandas, SciPy, scikit-learn, and more) to create powerful tools, replacing the need for VBA. By the end of this tutorial, you'll be equipped with practical examples that showcase how to plot and update stock market data, interact with APIs to retrieve results for Excel, and even generate a PDF stock report.

## Updated November 2026
Current yfinance (1.x) no longer returns an `Adj Close` column by default and gives even a single ticker two column levels, so `retrieve_stock_data` failed with `KeyError: "['Adj Close'] not in index"`. The function in the notebook now calls `yf.download(..., auto_adjust=False, multi_level_index=False)`, which brings back the `Adj Close` column with plain column names. Tested with yfinance 1.8 and pandas 3.1 (data cells only; the Excel steps are unchanged).

## Video Tutorial
[![YouTube Video](https://img.youtube.com/vi/_aPa9gZ1s0M/0.jpg)](https://youtu.be/_aPa9gZ1s0M)

## Learn Excel Automation with Python
If this repo helped you, my [Excel Automation Course](https://pythonandvba.com/excel-automation-course/) teaches the full workflow from zero: Python for Excel users, xlwings, pandas and real projects.

Also check out my other [tools and templates](https://pythonandvba.com/solutions).

## Connect with Me
- **YouTube:** [CodingIsFun](https://youtube.com/c/CodingIsFun)
- **Website:** [PythonAndVBA](https://pythonandvba.com)
- **LinkedIn:** [Sven Bosau](https://www.linkedin.com/in/sven-bosau/)
- **Contact:** [Get in Touch](https://pythonandvba.com/contact)
## Support
If you find this project helpful, consider buying me a coffee. 

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://pythonandvba.com/coffee-donation)
