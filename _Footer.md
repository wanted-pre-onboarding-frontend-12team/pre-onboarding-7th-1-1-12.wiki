1-1 팀에서 생각한 원티드 프리온보딩 프론트엔드 선발 과제의 Best Pratice를 만들기
========================================
리액트의 Best Practice에 대해서 생각해보기
----------------------------------------

1. 함수형 컴포넌트와 hook 사용하기

2. State 과용하지 않기

3. 같은 컴포넌트는 하나의 폴더에 정리하기  
Navbar 폴더에 Navbar 컴포넌트 파일, Navbar 스타일 시트, Navbar 관련 자바스크립트 파일, Navbar 컴포넌트 안에서 사용하는 asset 파일들을 다 모아 놓기  

4. array에 index를 key로 사용하지 않기  
고유한 값을 key로 사용해서 

5. 가급적 div 태그 사용 줄이기

6. 명명 규칙 준수하기

7. 반복적인 코드 피하기  
반복적인 코드를 컴포넌트로 만들어서 재사용하기 <- 컴포넌트 기반의 아키텍처의 장점~

8. Props를 사용할 때 구조 분해 할당 활용하기
```
//👎
const Button = (props) => {
 return <button>{props.text}</button>;
};
```
```
//👍
const Button = ({text}) => {
 return <button>{text}</button>;
};
```

9. map을 사용하여 동적으로 array를 랜더링하기
```
//👍
const Items = () => {
 const arr = ["item1", "item2", "item3", "item4", "item5"];
 return (
 <>
 {arr.map((elem, index) => {
 <li key={elem+index}>{elem}</li>;
 })}
 </>
 );
 };
```

10. 리액트 컴포넌트에 대한 테스트 코드 작성하기  


출처 : https://www.makeuseof.com/must-follow-react-practices/




