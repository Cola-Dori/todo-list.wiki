## 컬럼

<details>
<summary>컬럼 조회</summary>
<div markdown="1">

- `GET /columns`
    - **설명**: 화면에 구성에 필요한 모든 칼럼과 칼럼에 속한 카드들을 요청
    - **res**: get요청이어서 생략
    
    ```js
    {
      columns [
        column { 
    	  "id": string,
    	  "title" : string,
    	  "cards": [
            card {
    	      "id": string,
    	      "columnId": string,
    	      "title": string,
    	      "desc": string,
    	      "author": string,
    	  }, 
            card {},
            card {},
            ...
          ]
        },
        column {},
        column {},
        ...
      ]
    }
    ```
</div>
</details>

<br />

## 카드
<details>
<summary>카드 추가</summary>
<div markdown="2">

- `POST /card`
    - **설명** : card 등록 요청
    - req:
        
        ```js
        {  
          "columnId": string,
          "title": string,
          "desc": string,
          "author": string,
        }
        ```
        
    - res:
        
        ```js
        {
          "id": number,
          "columnId": string,
          "title": string,
          "desc": string,
          "author": string,
        }
        ```
</div>
</details>

<details>
<summary>카드 수정</summary>
<div markdown="3">

- `PATCH /card/:id`
    - **설명**: card 수정 요청
    - req:
        
        ```js
        {  
          "title": string,
          "desc": string,
        }
        ```
        
    - res:
        
        ```js
        {
          "id": number,
          "columnId": string,
          "title": string,
          "desc": string,
          "author": string,
        }
        ```
</div>
</details>

<details>
<summary>카드 삭제</summary>
<div markdown="3">

- `DELETE /card/:id`
    - **설명** : card 삭제 요청
    - res:
        ```js
        {
          "success": boolean
        }
        ```
</div>
</details>

