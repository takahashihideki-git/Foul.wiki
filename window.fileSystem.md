file: プロトコルでリクエストされたローカルリソース、または、ホーム画面にショートカットが追加された URL のリーソスは、window.fileSystem オブジェクトを通じて、ユーザーのローカルファイルシステムにアクセスすることができます。window.fileSystem には下記のメソッドが用意されています。

## window.fileSystem.open( settings )

### settings:Object

    fileSystem.open( {
        path: "/Users/me",
        success: function ( path, data ) {
            console.log( path );
            console.log( data );
        },
        error: function ( path, error ) {
            console.log( path );
            console.log( error );
        }
    } );

#### path:String
#### success:Function( path, data )
#### error:Function( path, error )

## window.fileSystem.save( settings )
## window.fileSystem.selectFolder( settings )
## window.fileSystem.getFiles( settings )
## window.fileSystem.exists( settings )
## window.fileSystem.exec( settings )


