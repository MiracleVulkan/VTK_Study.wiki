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

