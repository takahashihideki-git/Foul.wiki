file: プロトコルでリクエストされたローカルリソース、または、ホーム画面にショートカットが追加された URL のリーソスは、window.fileSystem オブジェクトを通じて、ユーザーのローカルファイルシステムにアクセスすることができます。window.fileSystem には下記のメソッドが用意されています。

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
        }
    } );

#### path:String

空文字またはフォルダのパスが指定された場合は、ファイル選択ダイアログを開き、ユーザーが指定したファイルを読み込みます。ファイルのパスが指定された場合は、ファイル選択ダイアログは開かれず、ただちに指定されたファイルを読み込みます。

#### success:Function( path:String, data:String )

ファイルの読み込みが成功したときに実行されます。

#### error:Function( path:String, error:Object )

ファイルの読み込みが失敗したときに実行されます。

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
        }
    } );

#### path:String

空文字またはフォルダのパスが指定された場合は、ファイル選択ダイアログを開き、ユーザーが指定したファイルに書き込みます。ファイルのパスが指定された場合は、ファイル選択ダイアログは開かれず、ただちに指定されたファイルに書き込みます。

#### success:Function( path:String )

ファイルへの書き込みが成功したときに実行されます。

#### error:Function( path:String, error:Object )

ファイルへの書き込みが失敗したときに実行されます。

## window.fileSystem.selectFolder( settings )



## window.fileSystem.getFiles( settings )
## window.fileSystem.exists( settings )
## window.fileSystem.exec( settings )


