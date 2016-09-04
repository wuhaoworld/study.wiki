首先引入 `numpy` 和 `matplotlib.pyplot`

```python
import numpy as np
import matplotlib.pyplot as plt
```

linspace 函数通过指定开始值、终值和元素个数来创建一维数组

```python
x = np.linspace(0, 10, 1001)
y = np.sin(x)
z = np.cos(x**2)
```
进行绘图
```python
plt.plot(x,y,label="$sin(x)$",color="red",linewidth=2)
plt.plot(x,z,"b--",label="$cos(x^2)$")
plt.xlabel("Time(s)")
plt.ylabel("Volt")
plt.title("PyPlot First Example")
plt.ylim(-2,2) # y 轴的上限和下限
plt.legend() #显示图例
plt.show() #在终端下录入的话，需要调用 show，在 jupyter notebook 中不调用也可以
```
效果如下：

![](http://7xossd.com1.z0.glb.clouddn.com/16-9-4/11313757.jpg)