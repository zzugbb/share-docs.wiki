## 介绍

> ESLint, 可组装的JavaScript和JSX检查工具 


`ESLint` 是一个插件化的 `javascript` 代码检测工具，它可以用于检查常见的 `JavaScript 代码错误`，也可以进行代码 `风格检查` ，这样我们就可以根据自己的喜好指定一套 `ESLint配置` ，然后应用到所编写的项目上，从而实现辅助编码规范的执行，有效控制项目代码的质量。


## 安装

```
npm install eslint --save-dev  //项目级安装

npm install -g eslint //全局安装
```

## **ESLint** 特点

* 默认规则包含所有 JSLint、JSHint 中存在的规则，易迁移；
* 规则可配置性高：可设置「警告」、「错误」两个 error 等级，或者直接禁用；
* 包含代码风格检测的规则（可以丢掉 JSCS 了）；
* 支持插件扩展、自定义规则。

## 配置方式

1. 使用 .eslintrc 文件（支持 JSON 和 YAML 两种语法）；
2. 在 package.json 中添加 eslintConfig 配置块；
3. 直接在代码文件中定义。

注意：

1. 若子目录中也包含 `.eslintrc` 文件, 则子目录会忽略根目录的配置文件，应用该目录中的配置文件。
2. 代码文件内配置的规则会覆盖配置文件里的规则。

例：

*package.json* 示例：
```json
{
  "name": "mypackage",
  "version": "0.0.1",
  "eslintConfig": {
    "env": {
      "browser": true,
      "node": true
    }
  }
}
```

*代码中使用* 示例:
```js
//禁用 ESLint
/* eslint-disable */
var obj = { key: 'value', }; // I don't care about IE8
/* eslint-enable */
```

## 编辑器中集成 **eslint**

* [详见官方说明](https://eslint.org/docs/user-guide/integrations)
* [vs code 集成](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)

### vs code 集成具体步骤

1. 下载 `ESLint` 插件，上述链接。
2. 保证安装了 `eslint`, 全局安装或项目安装。
3. 配置 `.eslintrc` 文件。//此步骤可以自定义配置，按照自己的风格。


## 构建过程集成

可以在 `gulp`, `webpack` 等构建过程中集成。

* [详见官方说明](https://eslint.org/docs/user-guide/integrations)

## 代码风格检测

统一的代码风格更具可读性、可维护性。
`ESLint`内置了一系列有关代码风格的规则，可以根据团队的编码规范设置。

[参考](https://eslint.org/docs/rules/#stylistic-issues)


## 自定义规则

显然，`ESLint` 内置的规则不可能包罗所有需求。可以通过插件实现自定义规则，这是 `ESLint` 最有卖点的功能。在 NPM 上以 `eslintplugin` 为关键词，可以搜索到很多插件，包括 `eslint-plugin-react`。


## 常见错误

1. `解析器相关`

    ![](https://github.com/zzugbb/share-docs/blob/master/resource/eslint1.png)

    默认解析器为 `Espree`, 此处改为 `Babel-ESLint`,一个对Babel解析器的包装，使其能够与 ESLint 兼容。

    ![](https://github.com/zzugbb/share-docs/blob/master/resource/eslint2.png)

2. `react 插件相关`

    ![](https://github.com/zzugbb/share-docs/blob/master/resource/eslint3.png)

    参考：[eslint-plugin-react](https://www.npmjs.com/package/eslint-plugin-react)

3. 等等...好多问题


## 示例

* [配置示例](https://github.com/zzugbb/react-demo/blob/master/react-demo1/.eslintrc)

此示例，是自己配置的一个例子，若想统一团队规范，可根据团队规范要求从而来定制规则。形成统一规范。


## 参考

* [eslint@官网](http://eslint.cn/)
* [ESLint 使用入门](https://csspod.com/getting-started-with-eslint/)