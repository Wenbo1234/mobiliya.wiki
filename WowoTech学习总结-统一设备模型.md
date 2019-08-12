# 基本概念

Bus
Class
device
Device driver


# Kobject
## 基本概念
Target：将大量不同功能的设备，以树状结构的形式，进行归纳，抽象，从而方便管理。
function:
1.通过parent指针，可以将所有Kobject以层次结构的形式组合起来。
2.使用一个引用计数（reference count），来记录Kobject被引用的次数，并在引用次数变为0时把它释放（这是Kobject诞生时的唯一功能）。
3.和sysfs虚拟文件系统配合，将每一个Kobject及其特性，以文件的形式，开放到用户空间（有关sysfs，会在其它文章中专门描述，本文不会涉及太多内容）。
注1：在Linux中，Kobject几乎不会单独存在。它的主要功能，就是内嵌在一个大型的数据结构中，为这个数据结构提供一些底层的功能实现。 
注2：Linux driver开发者，很少会直接使用Kobject以及它提供的接口，而是使用构建在Kobject之上的设备模型接口。

## 代码解析


# sysfs
## 基本概念
sysfs是一个基RAM的文件系统，它和Kobject一起，可以将kernel的数据结构导出到用户空间，以文件目录结构的形式，提供对这些数据结构（以及数据结构属性）的访问支持。

sysfs和Kobject的关系
attribute的概念
sysfs的文件系统操作接口.

## sysfs和Kobject的关系
将Kobject添加到Kernel时，create_dir会调用sysfs文件系统的创建目录接口，创建和Kobject对应的目录。


# device和device driver
## 前言
设备及设备驱动在kernel中的抽象、使用和维护；
设备及设备驱动的注册、加载、初始化原理；
设备模型在实际开发中的使用方法；

## struct device和struct device_driver

## 设备模型框架下驱动开发的基本步骤
1.分配一个struct device类型变量，填充必要信息后，把它注册到内核中；
2.分配一个struct device_driver类型变量，填充必要信息后，把它注册到内核中；

以上两个步骤的补充说明：

1. 一般情况下，Linux驱动开发很少直接使用device和device_driver，因为内核在它们之上又封装了一层，如soc device、platform device等等，而这些层次提供的接口更为简单、易用（也正是因为这个原因，本文并不会过多涉及device、device_driver等模块的实现细节）。

2. 内核提供很多struct device结构的操作接口（具体可以参考include/linux/device.h和drivers/base/core.c的代码），主要包括初始化（device_initialize）、注册到内核（device_register）、分配存储空间+初始化+注册到内核（device_create）等等，可以根据需要使用。

3. device和device_driver必须具备相同的名称，内核才能完成匹配操作，进而调用device_driver中的相应接口。这里的同名，作用范围是同一个bus下的所有device和device_driver。

4. device和device_driver必须挂载在一个bus之下，该bus可以是实际存在的，也可以是虚拟的。

5. driver开发者可以在struct device变量中，保存描述设备特征的信息，如寻址空间、依赖的GPIOs等，因为device指针会在执行probe等接口时传入，这时driver就可以根据这些信息，执行相应的逻辑操作了。

## 设备驱动的probe时机
自动触发和手动触发
1.将struct device类型的变量注册到内核中时自动触发；
2.将struct device_driver类型的变量注册到内核中时自动触发（driver_register）
3.手动查找同一bus下的所有device_driver，如果有和指定device同名的driver，执行probe操作（device_attach）
4.手动查找同一bus下的所有device，如果有和指定driver同名的device，执行probe操作（driver_attach）
5.自行调用driver的probe接口，并在该接口中将该driver绑定到某个device结构中----即设置dev->driver（device_bind_driver）

# BUS
## 概述



