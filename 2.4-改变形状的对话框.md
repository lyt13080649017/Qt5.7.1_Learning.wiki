## 2.4 改变形状的对话框
### 2.4.1 简介
两种：扩展对话框（extension dialog）和多页对话框（multi-page dialog）,纯代码和Qt Designer都可以实现。下面以排序界面为例介绍。
### 2.4.2 排序界面实例
1. 打开Qt->File->新建文件和项目，选择Qt和Qt设计师界面类(如下图)
![新建文件和项目](https://github.com/lyt13080649017/C-GUI-Qt4-Qt5.5.1-/blob/%E7%AC%AC%E4%BA%8C%E7%AB%A0%E5%AD%A6%E4%B9%A0%E7%BB%A7%E7%BB%AD/C%2B%2B%20GUI%20Qt4/%E7%AC%AC2%E7%AB%A0/2.4/2.4_1.png)
2. 选择界面模板：Dialog without buttons（如下图）
![选择界面模板](https://github.com/lyt13080649017/C-GUI-Qt4-Qt5.5.1-/blob/%E7%AC%AC%E4%BA%8C%E7%AB%A0%E5%AD%A6%E4%B9%A0%E7%BB%A7%E7%BB%AD/C%2B%2B%20GUI%20Qt4/%E7%AC%AC2%E7%AB%A0/2.4/2.4_2.png)
3. 选择类名：sortdialog及存储位置（如下图）
![选择类名](https://github.com/lyt13080649017/C-GUI-Qt4-Qt5.5.1-/blob/%E7%AC%AC%E4%BA%8C%E7%AB%A0%E5%AD%A6%E4%B9%A0%E7%BB%A7%E7%BB%AD/C%2B%2B%20GUI%20Qt4/%E7%AC%AC2%E7%AB%A0/2.4/2.4_3.png)
4. 项目管理：默认不添加到任何项目（如下图）
![项目管理](https://github.com/lyt13080649017/C-GUI-Qt4-Qt5.5.1-/blob/%E7%AC%AC%E4%BA%8C%E7%AB%A0%E5%AD%A6%E4%B9%A0%E7%BB%A7%E7%BB%AD/C%2B%2B%20GUI%20Qt4/%E7%AC%AC2%E7%AB%A0/2.4/2.4_4.png)
5. 完成以上4步后在Qt的左侧的文件系统中会有sortdialog.cpp/sortdialog.h/sortdialog.ui文件。打开.ui文件参照page24页添加相关元素。
6. 界面设计完成后，不必按照page27介绍的那样创建sortdialog.h/sortdialog.cpp文件，如5所示，这些文件由Qt5.5.1自动创建在sort文件夹
中了（这是Qt4和Qt5的区别）。
7. 在sort文件夹中新建工程sortdialog.pro，将sortdialog.cpp/sortdialog.h/sortdialog.ui文件加入工程（），参照page27/28页修改sortdialog.cpp/sortdialog.h内容，注意窗体中具体的元素的引用要使用ui->secondaryGroupBox->hide(),要#include "QComboBox.h",否则
无法调用QComboBox类的方法如ui->secondaryGroupBox->hide()。
8. 在sort的上一级文件夹下建立sort工程文件，新增加main.cpp文件进行测试






***
