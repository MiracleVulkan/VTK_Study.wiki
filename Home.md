# VTK 学习
## 1 VTK 渲染管线
### 1.1 Source,Filter,Mapper之间的联系
**source:** 指的是创建数据和读入数据类的统称，是VTK的数据源

**Filer:** Source中的数据传入到Filer中，Filter会对数据进行处理，生成新的数据

**Mapper:** 将Filter传出的数据变换，再传入到渲染引擎中渲染、显示，结束可视化管线
### 1.2 可视化管线的连接
传出数据是通过GetOutputPort()，传入数据是通过SetInputConnection()完成的。例如`cylinderMapper->SetInputConnection(cylinder->GetOutputPort());`

**注意：** 传出数据和传入数据的类型必须要一致，否则可能会报错。
### 1.3 可视化管线的执行
![执行](https://github.com/MiracleVulkan/VTK_Study/wiki/img/pircture0.png)

图中A和B属于**Source**，当**Filter** D发生改变时，C和G是不受影响的，不需要重新执行

VTK 采用一致叫做“惰性赋值”的方案来控制管线的执行，惰性赋值是指根据每个对象的内部修改时间来决定什么时候执行管线，只有当用户或者程序发出“请求数据”时，管线才会被执行。VtkObject类里有一个重要的成员MTime,管线里的每个vtkObject派生出来的对象都会跟踪自己的内部修改时间，当遇到“请求数据”时，该对象就会比较这个修改时间，如果修改时间发生改变，对象就会执行。换言之，VTK是采用命令驱动的方法来控制管线的执行，这种方法的好处就是，当对数据对象做了更改时，不必立即计算，只有当发出请求时才会开始处理，这样能最小化计算所需的时间，以便能够更流畅的与数据交互。
# 2 VTK的基本数据结构
## 2.1 数据的存储与表达
### vtkDataArray
VTK中内存分配采用连续内存，可以快速地创建、删除和遍历，称之为数据数组，用类`vtkDataArray`实现。数组数据的访问是基于索引的。
> `	vtkPointData* pointData = pointset->GetPointData();`

> `	int arrayNum = pointData->GetNumberOfArrays();`

> `	int pointNum = pointset->GetNumberOfPoints();`

> `     vtkDataArray* scalarAry = pointData->GetArray(i);`

> `	int iComponetNum = scalarAry->GetNumberOfComponents();`

* **arrayNum :** 代表的是每个顶点上有多少个属性。
* **iComponetNum :** 代表的是第i个属性有多少个数据成员。
