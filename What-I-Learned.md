# 📌 배운점

v-bind:src
- one way binding from the data to the template

v-model
- template to the data
- two way data binding -> if data value changes, the value in our template also changes.

## Communicating Events
React와 Vue는 서로 다른 방식으로 컴포넌트 간의 이벤트 전달을 처리하지만, 기본 개념은 동일합니다. 부모 컴포넌트가 자식 컴포넌트에 이벤트 핸들러를 전달하고, 자식 컴포넌트는 이벤트 발생 시 해당 핸들러를 호출합니다.

@submit.prevent="onSubmit"
- Prevents browser refresh