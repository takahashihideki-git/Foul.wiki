file: プロトコルでリクエストされたローカルリソース、または、ホーム画面にショートカットが追加された URL のリソースは、window.fileSystem オブジェクトを通じて、ユーザーのローカルファイルシステムにアクセスすることができます。window.fileSystem には下記のメソッドが用意されています。

## window.fileSystem.open( settings )

ファイルのデータを読み込みます。

### settings:Object

    fileSystem.open( {
        path: "/Users/me",
        success: function ( path, content ) {
            console.log( path );
            console.log( content );
        },
        error: function ( path, error ) {
            console.log( path );
            console.log( error );
        },
        encoding: "SJIS"
    } );

#### path:String

指定されない場合、またはフォルダのパスが指定された場合は、ファイル選択ダイアログを開き、ユーザーが指定したファイルを読み込みます。ファイルのパスが指定された場合は、ファイル選択ダイアログは開かれず、ただちに指定されたファイルを読み込みます。

#### success:Function( path:String, content:String )

ファイルの読み込みが成功したときに実行されます。ファイルのデータを 引数 content で取得できます。

#### error:Function( path:String, error:Object )

ファイルの読み込みが失敗したときに実行されます。

#### encoding:String

ファイルから読み込むデータの文字コードを指定します。省略した場合は、utf-8 でデータを読み込みます。

文字コード変換には、encoding-japanese モジュール https://www.npmjs.com/package/encoding-japanese を使用しています。
下記の文字コード名を指定することができます。

* 'UTF16'
* 'UTF16BE'
* 'UTF16LE'
* 'JIS'
* 'UTF8'
* 'EUCJP'
* 'SJIS'

## window.fileSystem.save( settings )

ファイルにデータを書き込みます。

### settings:Object

    fileSystem.save( {
        path: "/Users/me",
        content: "foo\nbar\n", 
        success: function ( path ) {
            console.log( path );
        },
        error: function ( path, error ) {
            console.log( path );
            console.log( error );
        },
        encoding: "SJIS"
    } );

#### path:String

指定されない場合、またはフォルダのパスが指定された場合は、ファイル選択ダイアログを開き、ユーザーが指定したファイルに書き込みます。ファイルのパスが指定された場合は、ファイル選択ダイアログは開かれず、ただちに指定されたファイルに書き込みます。

#### success:Function( path:String )

ファイルへの書き込みが成功したときに実行されます。

#### error:Function( path:String, error:Object )

ファイルへの書き込みが失敗したときに実行されます。

#### encoding:String

ファイルに書き込むデータの文字コードを指定します。省略した場合は、utf-8 でデータを書き込みます。

文字コード変換には、encoding-japanese モジュール https://www.npmjs.com/package/encoding-japanese を使用しています。
下記の文字コード名を指定することができます。

* 'UTF16'
* 'UTF16BE'
* 'UTF16LE'
* 'JIS'
* 'UTF8'
* 'EUCJP'
* 'SJIS'

## window.fileSystem.selectFolder( settings )

ユーザーが選択したフォルダのパスを取得します。

### settings:Object

    window.fileSystem.selectFolder( {
        path: "/Users/me",
        callback: function ( path ) {
            console.log( path )
  	}
    } );

#### path:String

指定されたパスを初期値として、フォルダ選択ダイアログを開きます。指定されていない場合、フォルダ選択ダイアログの初期値はシステムに依存します。

#### callback:Function( path:String )

ユーザーがフォルダを選択したときに実行されます。選択されたフォルダは、引数 path で取得できます。

## window.fileSystem.getFiles( settings )

指定されたフォルダに含まれるフォルダとファイルの一覧を取得します。

### settings:Object

    window.fileSystem.getFiles( {
        path: "/Users/me",
        success: function ( path, files ) {
            console.log( path );
            console.log( files );
        },
        error: function ( path, error ) {
            console.log( path );
            console.log( err );
        }
    } );

#### path:String

フォルダのパスを指定します。

#### success:Function( path:String, files:Array )

指定されたフォルダに含まれるフォルダとファイルの一覧の取得に成功したときに実行されます。フォルダとファイルの一覧は、引数 files で取得できます。files は次の形式のオブジェクトの配列です。

    {
        name:"foo.txt",
        size: 10,
        isDirectory:false,
        accessTime: 1434091396000
        modifiedTime: 1434091396000        
        changeTime: 1434091396000
        birthTime: 1433743600000
    }

##### name:String

フォルダ名、またはファイル名

##### size:Number

データサイズ (bytes)｡

##### isDirectory:Boolern

ディレクトリ（フォルダ）の場合、true となります。

##### accessTime,modifiedTime,changeTime,birthTime :Number

フォルダ、ファイルのタイムスタンプを、1970年1月1日午前00:00:00からの経過時間(ミリ秒)に変換した値です。
タイムスタンプの種類については下記の定義を参照してください。

https://nodejs.org/api/fs.html#fs_stat_time_values

#### error:Function( path:String, error:Object )

指定されたフォルダに含まれるフォルダとファイルの一覧の取得に失敗したときに実行されます。

## window.fileSystem.exists( settings )

フォルダまたはファイルの存在をチェックします。

### settings:Object

    window.fileSystem.exists( {
        path: path,
        callback: function ( path, status ) {
            console.log( path );
            console.log( status );
       }
    } );

#### path:String

フォルダまたはファイルのパスを指定します。

#### callback:Function( path:String, status:Boolean )

存在チェックが完了したときに実行されます。チェックの結果は、引数 status で取得できます。指定したパスのフォルダまたはファイルが存在する場合、true となります。

## window.fileSystem.exec( settings )

OSのコマンドを実行します。

### settings:Object

    window.fileSystem.exec( {
        path: "/Users/me",
        command: "cp foo.txt bar.txt",
        success: function ( stdout, stderr ) {
            console.log( stdout );
            console.log( stderr );
        },
        error: function ( error ) {
            console.log( error )
        },
        encoding: "SJIS"
    } );  

#### path:String

コマンドを実行するパス（カレントディレクトリ）を指定します。

#### command: String

OS で実行可能なコマンド行を指定します。

#### success:function( stdout:String, stderr:String )

コマンドの実行が完了したときに実行されます。コマンドの標準出力を引数 stdout で、標準エラー出力を stderr で取得できます。

#### error: function( error:Object )

コマンドの実行に失敗したときに実行されます。

#### encoding:String

標準出力、標準エラー出力の文字コードを指定します。省略した場合の文字コードは utf-8 になります。

文字コード変換には、encoding-japanese モジュール https://www.npmjs.com/package/encoding-japanese を使用しています。
下記の文字コード名を指定することができます。

* 'UTF16'
* 'UTF16BE'
* 'UTF16LE'
* 'JIS'
* 'UTF8'
* 'EUCJP'
* 'SJIS'