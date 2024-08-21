
<img src="https://github.com/user-attachments/assets/ef3e7490-a0b2-44f2-b268-fa7b9c233790" width="800px" />

<br/>
<br/>
<br/>

```
import React, { useState, useEffect } from 'react';
import styled from '@emotion/styled';

// 리터럴 타입 정의
type developerName = 'susan' | 'bell' | 'alex' | 'john';

// Props 인터페이스 정의
interface FormProps {
	name: developerName;
	age: number;
}

// 폼 컴포넌트 예시
const ExampleForm = ({ name, age }: FormProps) => {
	const [formData, setFormData] = useState({ name, age: age.toString() });

	// 폼 데이터 변경 핸들러
	const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
		const { name, value } = e.target;
		setFormData((prev) => ({ ...prev, [name]: value }));
	};

	// 컴포넌트 마운트 시 수행할 효과
	useEffect(() => {
		// 초기화 로직
	}, []);

	return (
		<StyledContainer>
			<img src="" alt="" />
			<div className="title">예제 폼</div>
			<div className="formBody">
				<input name="name" type="text" value={formData.name} onChange={handleChange} />
				<input name="age" type="text" value={formData.age} onChange={handleChange} />
			</div>
			<div className="buttonGroup">
				<button>저장</button>
				<button>취소</button>
			</div>
		</StyledContainer>
	);
};

// export default 위치
export default ExampleForm;

// Emotion 예시: 컴포넌트 그룹핑 시 'Container' 혹은 '~Container' 접미사 사용이 가능합니다.
const StyledContainer = styled.div`
	.title {
		padding: 23px 0;
	}
	.formBody {
		padding: 0 20px;
	}
	.buttonGroup {
		display: flex;
		gap: 6px;
		button:first-child {
			width: 100px;
		}
	}
`;



```