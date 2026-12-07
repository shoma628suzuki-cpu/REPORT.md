# 第11回 Webエンジニアリング演習 レポート
## 学籍番号
4724219
## ServerとClientの 分担図
import { todos } from "@/lib/todos-data"; 
import { AddTodoForm } from "./components/AddTodoForm"; 
import { TodoList } from "./components/TodoList"; 

export default function TodosPage() {
  return ( 
    <main> 
      <h1>TODO</h1> 
      <AddTodoForm /> 
      <TodoList todos={todos} />
    </main> 
    );
  }
## Propsの型と 境界を 置いた 理由
理由
一覧表示のようにブラウザで実行する必要がない処理をサーバー側で残し、クリックを扱う最小限の部分だけをブラウザで送るためである
"use client";

type ToggleButtonProps = {
  id: number;
  completed: boolean;
};

export function ToggleButton({ id, completed }: ToggleButtonProps) {
  const label = completed ? "完了" : "未完了";

  return (
    <button type="button" onClick={() => console.log(id)}>
      {label}
    </button>
  );
}
## 入力とクリックの確認
"use client";

type ToggleButtonProps = {
  id: number;
  completed: boolean;
};

export function ToggleButton({ id, completed }: ToggleButtonProps) {
  const label = completed ? "完了" : "未完了";

  return (
    <button type="button" onClick={() => console.log(id)}>
      {label}
    </button>
  );
}
1件目では完了のボタンが表示され、consoleには1と表示された。２件目も同様に表示された。
