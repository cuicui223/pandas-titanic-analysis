# Titanic 数据分析项目

本项目使用 Python pandas 对 Kaggle Titanic 公开数据集进行探索性数据分析。

## 项目目标

本项目的目标是通过一份真实的 CSV 数据集，练习 Python 数据分析中的基础流程，包括数据读取、数据查看、缺失值统计、分布分析、相关性分析、分组聚合、透视表分析和数据可视化。

通过这个项目，可以掌握 pandas、matplotlib、seaborn 和 Jupyter Notebook 在数据分析中的基本使用方法。

## 项目结构

```text
pandas-titanic-analysis/
│
├─ data/
│  └─ train.csv
│
├─ notebooks/
│  └─ 01_titanic_analysis.ipynb
│
├─ images/
│  ├─ missing_values.png
│  ├─ age_distribution.png
│  ├─ correlation_heatmap.png
│  └─ survival_story.png
│
├─ README.md
├─ requirements.txt
└─ .gitignore
```

## 使用的数据集

本项目使用 Kaggle 上的 Titanic 数据集。

数据文件为：

```text
data/train.csv
```

主要字段包括：

| 字段名         | 含义                  |
| ----------- | ------------------- |
| PassengerId | 乘客编号                |
| Survived    | 是否生存，0 表示未生存，1 表示生存 |
| Pclass      | 船舱等级                |
| Name        | 乘客姓名                |
| Sex         | 性别                  |
| Age         | 年龄                  |
| SibSp       | 船上兄弟姐妹或配偶数量         |
| Parch       | 船上父母或子女数量           |
| Ticket      | 船票编号                |
| Fare        | 票价                  |
| Cabin       | 船舱号                 |
| Embarked    | 登船港口                |

## 分析内容

本项目主要完成了以下分析任务：

1. 使用 pandas 读取 CSV 数据；
2. 查看数据的基本信息、字段类型和统计摘要；
3. 统计数据中的缺失值；
4. 绘制年龄分布直方图；
5. 绘制数值字段之间的相关性热力图；
6. 使用 groupby 分析不同性别、船舱等级和年龄组的生存率；
7. 使用 pivot_table 构建二维透视表；
8. 使用 merge 练习表连接操作；
9. 绘制一张能够讲述数据故事的图表。

## 主要分析结果

### 1. 缺失值情况

通过缺失值统计可以发现，Cabin 字段缺失最严重，Age 字段也存在一定缺失，Embarked 字段缺失较少。

这说明 Cabin 字段不适合作为直接分析的核心字段，而 Age 字段可以在后续分析中进行分组或填充处理。

![Missing Values](images/missing_values.png)

### 2. 年龄分布

Titanic 乘客年龄主要集中在 20 岁到 40 岁之间，同时也存在儿童和老年乘客。

这说明乘客年龄分布并不均匀，年龄可能会对生存率产生一定影响。

![Age Distribution](images/age_distribution.png)

### 3. 相关性分析

通过相关性热力图可以观察 Survived 与 Pclass、Fare、Age 等数值字段之间的关系。

其中，Pclass 与 Survived 存在一定负相关关系，说明船舱等级数字越小，也就是船舱等级越高，乘客的生存率可能越高。

![Correlation Heatmap](images/correlation_heatmap.png)

### 4. 性别和船舱等级对生存率的影响

通过分组分析和可视化可以发现，女性乘客整体生存率明显高于男性乘客；同时，一等舱乘客的生存率通常高于二等舱和三等舱乘客。

这说明 Titanic 乘客的生存机会并不是随机分布的，而是与性别、船舱等级等因素有关。

![Survival Story](images/survival_story.png)

## 使用到的 pandas 操作

本项目中使用了以下 pandas 基础操作：

```python
pd.read_csv()
df.head()
df.info()
df.describe()
df.isna().sum()
df.groupby()
pd.pivot_table()
df.merge()
pd.cut()
```

这些操作覆盖了 pandas 入门数据分析中最常见的使用场景。

## 如何运行项目

### 1. 克隆项目

```bash
git clone https://github.com/你的用户名/pandas-titanic-analysis.git
cd pandas-titanic-analysis
```

### 2. 安装依赖

```bash
pip install -r requirements.txt
```

### 3. 启动 Jupyter Notebook

```bash
jupyter notebook
```

### 4. 打开 Notebook 文件

在 Jupyter 页面中打开：

```text
notebooks/01_titanic_analysis.ipynb
```

然后按照 Notebook 中的代码顺序运行即可。

## 技术栈

本项目使用的主要工具和库包括：

* Python
* pandas
* numpy
* matplotlib
* seaborn
* Jupyter Notebook
* Git
* GitHub

## 项目总结

本项目完成了一个基础但完整的数据分析流程。

从读取 CSV 数据开始，依次进行了数据查看、缺失值统计、分布分析、相关性分析、分组聚合、透视表分析和可视化展示。

通过 Titanic 数据集可以发现，乘客的生存率与性别、船舱等级、年龄等因素有关。其中，女性乘客和高等级船舱乘客的生存率更高。

这个项目适合作为 pandas 入门练习项目，也可以作为个人 GitHub 上的第一个数据分析项目。
