首先开启 Jupyter notebook

    jupyter notebook

在 jupyter notebook 中直接显示图表：

```python
%matplotlib inline 
```

Pandas通过整合 matplotlib 实现了基于 DataFrame 的一些作图功能。下面的数据是每年美国男女出生数据：

```python
url = 'http://s3.amazonaws.com/assets.datacamp.com/course/dasi/present.txt'
present = pd.read_table(url, sep=' ')
present.shape //获取行和列(63, 3)
present.columns
```

```python
Index([u'year', u'boys', u'girls'], dtype='object')
```

可以看到这个数据集共有63条记录，共有三个字段：Year，boys，girls。为了简化计算将year作为索引

```python
present_year = present.set_index('year')
```

plot是画图的最主要方法，Series和DataFrame都有plot方法。

可以这样看一下男生出生比例的趋势图：

```python
present_year['boys'].plot()
```

![](http://upload-images.jianshu.io/upload_images/538-8f33cdeacf5991c0.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

男女对比图：

    present_year.plot()

![](http://upload-images.jianshu.io/upload_images/538-6cd24f9fd580c186.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

plot默认生成是曲线图，你可以通过kind参数生成其他的图形，可选的值为：line, bar, barh, kde, density, scatter。柱形图：
    
    present_year[:10].plot(kind='bar')

![](http://upload-images.jianshu.io/upload_images/538-6b8319f8411777a0.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

横着的柱状图

    present_year[:10].plot(kind='barh')

![](http://upload-images.jianshu.io/upload_images/538-0f1cd6a9181103b1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

堆叠图

```python
present_year[:12].plot(kind='bar', stacked=True)
```

![](http://upload-images.jianshu.io/upload_images/538-323fbcb383ee82fb.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## 散点图
plot也可以画出散点图。使用kind='scatter', x和y指定x轴和y轴使用的字段。

```python
present_year.plot(x='boys', y='girls', kind='scatter')
```