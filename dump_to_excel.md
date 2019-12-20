# 使い方
* `./data`の中に実験データのフォルダを作る

  ex)
  ```
  C:.
  │  .gitignore
  │  README.md
  │  requirements.txt
  │  
  ├─data
  │  │  README.md
  │  │  
  │  └─20191216 //新しく追加したフォルダ
  │ 
  ├─src
  │
  └─template
  ```
* フォルダの中にデータを入れる

  ex)
  ```
  C:.
  │  .gitignore
  │  README.md
  │  requirements.txt
  │  
  ├─data
  │  │  README.md
  │  │  
  │  └─20191216 
  │        air.txt
  │        gly70.txt
  │        gly90.txt
  │        water.txt
  │ 
  ├─src
  │
  └─template
  ```
* パラメータを設定
  `./template/dump-to-excel-params.yml`をコピーしデータフォルダの中に`params.yml`として保存

  ex)
  ```
  C:.
  │  .gitignore
  │  README.md
  │  requirements.txt
  │  
  ├─data
  │  │  README.md
  │  │  
  │  └─20191216 
  │        params.yml // 新しく追加
  │        air.txt
  │        gly70.txt
  │        gly90.txt
  │        water.txt
  │ 
  ├─src
  │
  └─template
      simple-plot-params.yml
  ```
* simple_plotでデータパスを設定
  ```
  if __name__ == "__main__":
    data_path = r"./data/20191216" // ここを設定
              .
              .
              .
  ```
* 実行
  ```
  py src\dump\dump_to_excel.py
  ```