# IgrDataGrid コードで行を選択する。

IgrDataGrid で、コードから行を選択するサンプルです。
`IgrDataGrid` の `selectedItems` コレクションに、選択したい行のデータを追加すると、その行が選択されます。このサンプルでは、ボタンを押すたびに、次の行を選択します。

詳しい解説は、KB 記事「[IgrDataGrid コードで行を選択する。](https://kb.jp.infragistics.com/?p=6506)」を参照してください。

## ポイント

- [src/MyGrid.tsx](src/MyGrid.tsx): ボタンのクリックで、`selectedItems.clear()` のあと `selectedItems.add()` でデータを追加して、1 行だけ選択しています。

## 実行方法

Node.js と npm が必要です。以下のコマンドで実行できます。

```powershell
npm install
npm start
```

このサンプルは、作成時点の版 (IgrDataGrid) のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
