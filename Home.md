# nrm
nrm(npm registry manager )是npm的镜像源管理工具，有时候国外资源太慢，使用这个就可以快速地在 npm 源间切换
```bash
$ npm install -g nrm
```

## nrm操作
1、查询当前可发布仓库
```bash
$ nrm ls
```
查询结果如下,*为当前源地址：
```bash
* npm -------- https://registry.npmjs.org/
  yarn ------- https://registry.yarnpkg.com/
  cnpm ------- http://r.cnpmjs.org/
  taobao ----- https://registry.npm.taobao.org/
  nj --------- https://registry.nodejitsu.com/
  npmMirror -- https://skimdb.npmjs.com/registry/
  edunpm ----- http://registry.enpmjs.org/
  lichi ------ https://npm.ops.yunlizhi.cn/
```

2、添加仓库
```bash
$ nrm add 仓库名 仓库地址
```
比如：nrm add taobao http://registry.npm.taobao.org/

3、切换仓库
```bash
$ nrm use taobao
```

3、删除仓库
```bash
$ nrm del taobao
```