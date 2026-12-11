# tdxpy

### Install

- tdx

1. https://www.tdx.com.cn/soft.html
2. https://help.tdx.com.cn/quant/docs/markdown/mindoc-1cfsjkbf8f3is/mindoc-1d00kk3jsibbc.html#_2-1-%E4%BD%BF%E7%94%A8vscode%E8%BF%90%E8%A1%8Cpy

- py

```
pip install numpy -i https://pypi.tuna.tsinghua.edu.cn/simple
pip install pandas -i https://pypi.tuna.tsinghua.edu.cn/simple
pip install backtrader -i https://pypi.tuna.tsinghua.edu.cn/simple
pip install vectorbt -i https://pypi.tuna.tsinghua.edu.cn/simple
pip install ta-lib -i https://pypi.tuna.tsinghua.edu.cn/simple
pip install matplotlib -i https://pypi.tuna.tsinghua.edu.cn/simple
```

- test

```
import sys
import os
# c:\new_tdx64\PYPlugins\user\tdxdata_test.py
# 1. 定义通达信安装根目录
tdx_install_path = r"C:\new_tdx64"  # 请修改为你自己的通达信路径

# 2. 拼接出 PYPlugins/user 的绝对路径
pyplugins_user_path = os.path.join(tdx_install_path, "PYPlugins", "user")

# 3. 将该路径插入到 sys.path 的第一位，确保优先加载
sys.path.insert(0, pyplugins_user_path)

# 4. 现在可以愉快地导入了
from tqcenter import tq
```

- demo

```
import numpy as np 
import pandas as pd 


import sys
import os

# 1. 定义通达信安装根目录
tdx_install_path = r"C:\new_tdx64"  # 请修改为你自己的通达信路径

# 2. 拼接出 PYPlugins/user 的绝对路径
pyplugins_user_path = os.path.join(tdx_install_path, "PYPlugins", "user")

# 3. 将该路径插入到 sys.path 的第一位，确保优先加载
sys.path.insert(0, pyplugins_user_path)

# 4. 现在可以愉快地导入了
from tqcenter import tq
tq.initialize(__file__)
df = tq.get_market_data(
        field_list=[],
        stock_list=['688318.SH'],
        start_time='20251220',
        end_time='',
        count=1,
        dividend_type='none',
        period='1d',
        fill_data=True
    )
print(df)
```

- transpose

```
import numpy as np 
import pandas as pd 


import sys
import os

# 1. 定义通达信安装根目录
tdx_install_path = r"C:\new_tdx64"  # 请修改为你自己的通达信路径

# 2. 拼接出 PYPlugins/user 的绝对路径
pyplugins_user_path = os.path.join(tdx_install_path, "PYPlugins", "user")

# 3. 将该路径插入到 sys.path 的第一位，确保优先加载
sys.path.insert(0, pyplugins_user_path)

# 4. 现在可以愉快地导入了
from tqcenter import tq
tq.initialize(__file__)
df = tq.get_market_data(
        field_list=[],
        #stock_list=['688318.SH'],
        stock_list=['AVAV.US'],
        start_time='20251220',
        end_time='',
        count=1,
        dividend_type='none',
        period='1d',
        fill_data=True
    )

def raw_data_to_dataframe_complete(raw_data):
    """
    通用转换函数：将原始字典数据转换为标准的 DataFrame
    """
    if not raw_data:
        return pd.DataFrame()

    fields = list(raw_data.keys())
    # 取第一个字段获取股票列表和日期索引
    first_field = fields[0]
    first_df = raw_data[first_field]

    # 确保原始数据是DataFrame格式
    if isinstance(first_df, pd.DataFrame) and hasattr(first_df, 'columns'):
        stock_codes = first_df.columns.tolist()
        df_list = []

        # 遍历每一只股票
        for stock_code in stock_codes:
            stock_data = {}

            # 遍历每一个字段，提取该股票的数据
            for field in fields:
                field_data = raw_data[field]

                # 安全获取数据
                if isinstance(field_data, pd.DataFrame) and stock_code in field_data.columns:
                    stock_data[field] = field_data[stock_code].values
                else:
                    stock_data[field] = np.nan

            # 构建该股票的临时DataFrame
            stock_df = pd.DataFrame(stock_data)
            stock_df['股票代码'] = stock_code

            # 补充日期索引
            if hasattr(first_df, 'index'):
                stock_df['日期'] = first_df.index

            df_list.append(stock_df)

        # 合并所有股票数据
        if df_list:
            final_df = pd.concat(df_list, ignore_index=True)
            # 调整列顺序：代码、日期、指标...
            col_order = ['股票代码', '日期'] + fields
            return final_df[col_order]

    return pd.DataFrame()
df_standard = raw_data_to_dataframe_complete(df)
print("\n标准格式DataFrame:")
print(df_standard)
```
