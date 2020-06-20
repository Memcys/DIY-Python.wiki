# Matplotlib 极简推荐
[Matplotlib](matplotlib.org/) 具有极高的可配置性。

样式
----
如果你觉得默认样式平淡无奇，不妨试试其提供的其他样式。通过
```python
import matplotlib.pyplot as plt
plt.style.available
```
可以查看可用的样式。例如，我得到的输出是
```
['Solarize_Light2',
 '_classic_test_patch',
 'bmh',
 'classic',
 'dark_background',
 'fast',
 'fivethirtyeight',
 'ggplot',
 'grayscale',
 'seaborn',
 'seaborn-bright',
 'seaborn-colorblind',
 'seaborn-dark',
 'seaborn-dark-palette',
 'seaborn-darkgrid',
 'seaborn-deep',
 'seaborn-muted',
 'seaborn-notebook',
 'seaborn-paper',
 'seaborn-pastel',
 'seaborn-poster',
 'seaborn-talk',
 'seaborn-ticks',
 'seaborn-white',
 'seaborn-whitegrid',
 'tableau-colorblind10']
```
以下方式将其中两套样式结合后使用：
```
plt.style.use(['seaborn-darkgrid', 'seaborn-notebook'])
```

TeX 支持
--------
假设你的系统有 TeX 工具。如果你想以 TeX 控制 Matplotlib 中的文字公式等，一种设置方式是（参见 https://matplotlib.org/3.2.1/tutorials/text/usetex.html）
```
from matplotlib import rc
rc('font',**{'family':'sans-serif','sans-serif':['Helvetica']})
## for Palatino and other serif fonts use:
#rc('font',**{'family':'serif','serif':['Palatino']})
rc('text', usetex=True)
```
注意选择合适的字体。

这一部分比较复杂，我没有缕清关系，故不做赘述。

单位支持
-------
需要给横纵轴加上单位时，可以直接以 `xlabel` 等方式标记，也可以考虑至少以下两种方案：
- [Astropy 的 Quantity_support](https://docs.astropy.org/en/stable/visualization/matplotlib_integration.html#plotting-quantities)
- [matplotlib.units](https://matplotlib.org/3.1.3/api/units_api.html)