# 第12回 Webエンジニアリング演習　レポート
## 学籍番号
4724219
## Promiseとawaitの 役割
説明
　Promiseは非同期処理の後で得られる結果を表す仕組みであり、
　getTodos()はPromise<Todo[]>を返す。async関数内でawaitを使うと、
　結果が得られるまでその関数の続きを一時停止して待つことができ、受け取った後はTodo[]として扱える。
コード
　await connection(); const todos = await getTodos(); 
## 4状態と 表示ファイルの対応
コード
export default function Loading() {
    return <main><h1>TODO</h1><p>TODOを読み込み中...</p></main>;
}

"use client"; 
type ErrorProps = { error: Error; reset: () => void };

export default function TodoError({ reset }: ErrorProps) { 
    return ( 
     <main> 
        <h1>TODOを取得できなかった</h1> 
        <p>時間をおいて再試行する。</p> 
        <button onClick={() => reset()}>再試行</button> 
     </main> 
    ); 
}
確認結果
待機：/todosアクセス時に約1.5秒間TODOを読み込み中と表示された
成功：取得完了後にTODO一覧が確認された
失敗：throw new Errorにして確認したところ、error.tsxの案内と再試行ボタンが表示され、
失敗が残っている間は再試行しても再び失敗し、return todosに戻したあとに正常に戻った
## 0件表示の 実装と 確認
コード
<main>
      <h1>TODO</h1> 
      <AddTodoForm /> 
      {todos.length === 0 ? (
        <p>登録されているTODOはない。</p>
      ) : (
      <TodoList todos={todos} />
      )}
    </main> 
確認結果
getTodosを一時的にreturn []にして/todosを開くと、見出しと入力欄は表示されたまま登録されているTODOはない。が表示された。
確認後は return todos に戻し、1件以上の表示に戻ることを確認した
