
<img src="https://github.com/user-attachments/assets/ac8c30e3-8421-423b-850f-ab6466a515b6" width="800px" />

<br/>
<br/>
<br/>

```
import React, { useState, useEffect } from 'react';
import styled from '@emotion/styled';

// Props 인터페이스 정의
interface IFormProps {
	name: string;
	age: number;
}

// 폼 컴포넌트 예시
const ExampleForm = ({ name, age }: IFormProps) => {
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

// 스타일 컴포넌트 예시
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