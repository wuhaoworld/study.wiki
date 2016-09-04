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

### 绘制柱状图

```python
import numpy as np
from matplotlib import pyplot as plt
plt.figure(figsize=(9,6))
X = np.arange(8)+1
#Y1 = np.random.uniform(0.5,1.0,n)
Y1 = [0.1,0.2,0.3,0.1,0.2,0.3,0.1,0.2]
Y2 = np.random.uniform(0.5,1.0,n)
plt.bar(X,Y1,width = 0.35,facecolor = 'lightskyblue',edgecolor = 'white')
#width:柱的宽度
plt.bar(X+0.35,Y2,width = 0.35,facecolor = 'yellowgreen',edgecolor = 'white')
plt.ylim(0,+1.25)
## 加上 Text
for x,y in zip(X,Y1):
    plt.text(x+0.2, y+0.05, '%.2f' % y, ha='center', va= 'bottom')

for x,y in zip(X,Y2):
    plt.text(x+0.6, y+0.05, '%.2f' % y, ha='center', va= 'bottom')
plt.show()
```

![](http://7xossd.com1.z0.glb.clouddn.com/16-9-4/4870272.jpg)