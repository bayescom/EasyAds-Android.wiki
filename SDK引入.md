**方式一(推荐)**：

使用Gradle 添加依赖，在项目根目录的build.gradle 文件中添加 `JitPack` 仓库

```
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```
在项目module目录下的build.gradle 文件中添加SDK内容依赖

```

```

**方式二**：

将`EasyAds`项目以`Library`的形式导入APP项目工程。