## 環境設定

### 事前にNode.jsをインストールする
  - [React Tutorialの環境設定](https://qiita.com/gumiTECH/items/4b82e4e3757f226df6b0)を参考する

### Vue.jsをインストールする
  - vueをインストールします。コマンドプロンプトで以下コマンドを実行して下さい。
```
npm install vue
```

  - 次にvue.jsの開発ツール「@vue/cli」をインストールします。コマンドプロンプトで以下コマンドを実行して下さい。
```
npm install -g @vue/cli
```
  - 次に以下コマンドを実行し、正常にインストールが完了したか確認します。
```
vue --version
```
  - バージョンが表示されれば、Vue.jsのインストールが正常に完了しています。

![image](https://github.com/JungSungHo/Vue-Tutorial/assets/54012726/399b9d62-e3d3-4773-8f71-79f585544c7d)

## プロジェクトの作成と起動
以下コマンドを実行しプロジェクトを作成します。※プロジェクト名は任意です。
```
vue create プロジェクト名
```
途中で「Please pick a preset」と聞かれますが、そのまま「Enter」キーをクリックして下さい。プロジェクト作成後は、まず作成したプロジェクトの配下へ移動します。

![image](https://github.com/JungSungHo/Vue-Tutorial/assets/54012726/7dbf4514-d4d0-4f77-8b59-27e66c355fe9)

![image](https://github.com/JungSungHo/Vue-Tutorial/assets/54012726/2cf7a8b7-42fe-4b44-9e12-f95ba8f18fa9)

cd プロジェクト名
以下コマンドでプロジェクトを起動します。

```
npm run serve
```
ブラウザで `http://localhost:8080/` にアクセスすると、プロジェクトの起動画面が表示されます。

![image](https://github.com/JungSungHo/Vue-Tutorial/assets/54012726/5e7b772a-0337-4f5e-8bc3-0c2349ed9962)

これでVue.jsのインストールは完了です。