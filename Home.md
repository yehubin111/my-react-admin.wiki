# React-Admin后台管理系统开发文档


* [一. 技术选型](#技术选型) 
* [二. 开发规范](#开发规范)  
	* [主要目录结构](#)
	* [命名规范](#)  
* [三. 全局组件](#全局组件)  
	* [MainTable](#)  
	* [MainForm](#)  
	* [ImageView](#)
 
 
### 技术选型
* 基础框架：react
* 脚手架：create-react-app (cra)
* 路由：react-router
* 状态管理：react-redux
* 网络请求：axios
* css预处理：sass scss
* 组件库：antd
* ui风格参考：[ant-pro](https://preview.pro.ant.design/)


### 开发规范
##### 一、主要目录结构
1. public
    * 主要存放无需编译的js文件、favicon等静态文件资源
2. src
    * actions 存放redux actions操作
    * assets 存放项目图片、css等一些静态资源
    * components 全局通用组件
    * constants redux动作命名规范
    * layouts 结构布局相关组件
    * pages 页面
    * reducers redux状态处理存放
    * router 路由配置、一级路由生成
    * service 网络请求api封装
    * utils 工具类js
    * defaultConfig.js 项目基本配置文件
    * index.js 入口文件
    * setupProxy.js 配置网络请求域名代理

##### 二、命名规范
1. 函数方法
    * 驼峰命名方式
    * 动作+语义化的动作对象

    场景 | 动作关键字 | 说明 | 举例
    ---- | ---- | ---- | ----
    页面 | get | 获取数据 | getBannerList 获取banner管理列表数据
        | change | 改变状态（多用于页面内弹框的显示隐藏操作） | changeAddStatus 改变新增动作弹框状态
        | set | 设置数据 | setSortData 设置筛选数据
        | to | 其他操作（edit，create，delete）页面操作相关方法 | toEditBanner 去编辑banner
    redux | request | 网络请求api（service文件夹下，封装网络请求api专用） | requestBannerList requestBannerListStatus
        | save | 保存数据（actions文件夹下，存储数据到reducers专用） | saveUserList 保存用户列表
    组件 | on | 传递给组件的方法映射（建议不要超过2个单词） | onChange/onSubmit
        | handle | 传递给组件的回调函数 | handleChange/handleSubmit
2. 变量
    * 驼峰命名方式
    * 不要与功能方法、组件回调方法命名规则冲突
3. 常量
    * 全大写，下划线分割 比如PROCESS_ENV
4. 组件
    * 首字母大写的驼峰命名方式 比如 BannerTable
5. 类
    * 首字母大写的驼峰命名方式 比如 class Axios { }
6. api.js接口对应命名
    * 取接口各部分path，合并驼峰命名
    * 比如 skuList: "/sku/list"



### 全局组件
##### MainTable

##### MainFormItems

##### ImageView

##### Category