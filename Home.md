## GCC
程式語言編輯器，可支援C、C++、JAVA、GO等多種語言
## GDB
GCC的除錯工具
## 編譯器
原始碼（source code) -> 預處理器（preprocessor） -> 編譯器（compiler） -> 組譯程式（assembler） -> 目的碼（object code） -> 連結器（linker） -> 執行檔（executables）
## 組譯器
組語 -> 目的檔
## 載入器
將目的檔載入至記憶體
## 連結器
目的檔 -> 執行檔
## 連結
動態連結：需考慮在使用者的電腦上函式庫檔案是否存在及版本問題，生成的可執行檔體積較小<br>
靜態連結：只需保證在開發者的電腦有正確的函式庫檔案，在以二進位發布時不需考慮在使用者的電腦上函式庫檔案是否存在及版本問題，但生成的可執行檔體積較大
## 高階語言
利用生成規則(BNF、EBNF等)描述語法<br>
對語法樹編譯、直譯<br>
語彙層次：正規表達式(Regular Expression)<br>
語意層次：上下文無關文法(Context-free Grammar)<br>
