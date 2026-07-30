
`***`
`📦 frontend`
 `┣ 📂 public`
 `┃ ┣ 📂 icons                                                # favicon.ico, logo.svg 등`
 `┃ ┗ 📂 images                                            # default-profile.jpg 등`
 `┣ 📂 src                                                        # 실제 소스 코드`
 `┃ ┣ 📂 apis                                                 # Axios 인스턴스 및 API 호출 함수`
 `┃ ┃ ┣ 📄 axiosInstance.js`
 `┃ ┃ ┗ 📄 userApi.js`
 `┃ ┣ 📂 components                                 # 재사용 가능한 UI 컴포넌트`
 `┃ ┃ ┣ 📄 GNB.jsx`
 `┃ ┃ ┗ 📄 Button.jsx`
 `┃ ┣ 📂 hooks                                             # 커스텀 훅`
 `┃ ┃ ┣ 📄 useAuth.js`
 `┃ ┃ ┗ 📄 useFetch.js`
 `┃ ┣ 📂 pages                                             # 각 페이지 컴포넌트`
 `┃ ┃ ┣ 📄 MainPage.jsx`
 `┃ ┃ ┗ 📄 LoginPage.jsx`
 `┃ ┣ 📂 store                                              # Zustand 전역 상태 관리 저장소`
 `┃ ┃ ┗ 📄 useUserStore.js`
 `┃ ┣ 📂 utils                                               # 공통 유틸리티 함수`
 `┃ ┃ ┗ 📄 formatDate.js`
 `┃ ┗ 📄 index.css                                       # 스타일링`
 `┃ ┣ 📄 App.jsx                                         # 최상위 컴포넌트 (라우팅 설정)`
 `┃ ┗ 📄 main.jsx                                        # React 앱 진입점`