## useDebounce

### 상세 설명


- 검색관련 API 요청시 디바운스를 걸어주면서, 낭비되는 요청을 줄일 필요가 있었습니다.
- 디바운스 관련 훅을 통해서 이를 구현하고자 하였습니다.
- 즉, 불필요한 요청을 줄이고자 할때, 사용하는 것이 좋습니다.

### 사용 예시 코드

```tsx

const ExampleComponent = () => {
  const [inputValue, setInputValue] = useState("");
  const debouncedInputValue = useDebounce(inputValue, 300);

  const handleChange = (event) => {
    setInputValue(event.target.value);
  };

  return (
    <div>
      <label>
        Type something:
        <input type="text" value={inputValue} onChange={handleChange} />
      </label>

      <p>Debounced value: {debouncedInputValue}</p>
    </div>
  );
};

export default ExampleComponent;


```