file: プロトコルでリクエストされたローカルリソース、または、ホーム画面にショートカットが追加された URL のリソースのロードが完了すると、Foul は リソースから window.fileSystem オブジェクトが使用できるようにセッティングし、セッティングが完了した時点で  window.onFoul 関数を実行します。

window.onFoul が実行されるタイミングは、window.onload よりも後になります。

    window.onload = function () {
        console.log( "load." );
    }

    window.onFoul = function () {
        console.log( "set up." );
        fileSystem.exists( "/Users/me/foo.txt", function ( path, status ) {
            console.log( status );
        } )
    }

    // console
    // load.
    // set up.
    // true 
