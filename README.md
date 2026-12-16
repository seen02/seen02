# 강신정 · Seen

Java와 Spring Boot로 백엔드를 개발합니다. AI 기능을 서비스에 연결하고 AWS 배포를 자동화해 왔으며, 기능을 만든 뒤에도 팀이 쉽게 운영하고 개선할 수 있는 구조를 고민합니다.

## 기술 스택

<table>
  <tr>
    <th scope="row" align="left" valign="middle">백엔드</th>
    <td>
      <img src="./assets/tech-stack/java.svg" width="24" height="24" align="middle" alt="">&nbsp;Java
      &ensp; <img src="./assets/tech-stack/spring.svg" width="24" height="24" align="middle" alt="">&nbsp;Spring&nbsp;Boot
      &ensp; <img src="./assets/tech-stack/jpa.svg" width="24" height="24" align="middle" alt="">&nbsp;JPA
      &ensp; <img src="./assets/tech-stack/querydsl.svg" width="24" height="24" align="middle" alt="">&nbsp;Querydsl
      &ensp; <img src="./assets/tech-stack/python.svg" width="24" height="24" align="middle" alt="">&nbsp;Python
      &ensp; <img src="./assets/tech-stack/fastapi.svg" width="24" height="24" align="middle" alt="">&nbsp;FastAPI
      &ensp; <img src="./assets/tech-stack/nodejs.svg" width="24" height="24" align="middle" alt="">&nbsp;Node.js
    </td>
  </tr>
  <tr>
    <th scope="row" align="left" valign="middle">데이터</th>
    <td>
      <img src="./assets/tech-stack/mysql.svg" width="24" height="24" align="middle" alt="">&nbsp;MySQL
      &ensp; <img src="./assets/tech-stack/redis.svg" width="24" height="24" align="middle" alt="">&nbsp;Redis
      &ensp; <img src="./assets/tech-stack/postgresql.svg" width="24" height="24" align="middle" alt="">&nbsp;PostgreSQL
      &ensp; <img src="./assets/tech-stack/pgvector.svg" width="24" height="24" align="middle" alt="">&nbsp;pgvector
    </td>
  </tr>
  <tr>
    <th scope="row" align="left" valign="middle">AI&nbsp;연동</th>
    <td>
      <img src="./assets/tech-stack/gemini.svg" width="24" height="24" align="middle" alt="">&nbsp;Gemini&nbsp;API
      &ensp; <img src="./assets/tech-stack/ollama.svg" width="24" height="24" align="middle" alt="">&nbsp;Ollama
      &ensp; <img src="./assets/tech-stack/codex.svg" width="24" height="24" align="middle" alt="">&nbsp;Codex&nbsp;CLI
    </td>
  </tr>
  <tr>
    <th scope="row" align="left" valign="middle">인프라·배포</th>
    <td>
      <img src="./assets/tech-stack/ec2.svg" width="24" height="24" align="middle" alt="">&nbsp;AWS&nbsp;EC2
      &ensp; <img src="./assets/tech-stack/rds.svg" width="24" height="24" align="middle" alt="">&nbsp;AWS&nbsp;RDS
      &ensp; <img src="./assets/tech-stack/s3.svg" width="24" height="24" align="middle" alt="">&nbsp;AWS&nbsp;S3
      &ensp; <img src="./assets/tech-stack/docker.svg" width="24" height="24" align="middle" alt="">&nbsp;Docker&nbsp;Compose
      &ensp; <img src="./assets/tech-stack/githubactions.svg" width="24" height="24" align="middle" alt="">&nbsp;GitHub&nbsp;Actions
    </td>
  </tr>
</table>

## 대표 프로젝트

<table>
  <tr>
    <td width="44%" align="center" valign="middle">
      <a href="https://github.com/seen02/mAIpt"><img src="./assets/projects/maipt.png" width="100%" alt="마이피티 대표 화면"></a>
    </td>
    <td valign="middle">
      <h3>마이피티 (mAIpt)</h3>
      <p><b>혼자 운동하는 사람 곁에 PT 선생님을 붙여 주는 앱</b></p>
      <p>카메라가 자세를 보고 음성으로 코칭하며,<br>운동이 끝나면 AI가 지난 기록과 비교한 리포트를 써 줍니다.</p>
      <ul><li>Google Play 출시</li><li>AWS 배포와 모니터링</li><li>Redis</li><li>서버 전체 담당</li></ul>
      <p><a href="https://play.google.com/store/apps/details?id=com.maipt"><b>Google Play ↗</b></a> &nbsp;·&nbsp; <a href="https://github.com/seen02/mAIpt"><b>GitHub ↗</b></a></p>
    </td>
  </tr>
  <tr>
    <td width="44%" align="center" valign="middle">
      <a href="https://github.com/seen02/geo-project"><img src="./assets/projects/frame.png" width="100%" alt="FRAME 대표 화면"></a><br><sub>위성영상 © Google</sub>
    </td>
    <td valign="middle">
      <h3>FRAME</h3>
      <p><b>사진 한 장으로 촬영 위치와 조건을 찾아 주는 AI 도구</b></p>
      <p>사진을 올리면 AI가 사진 속 단서로 촬영 위치를 찾고,<br>어디에 서서 몇 mm 렌즈로 언제 찍으면 되는지<br>위성 지도 위에 보여 줍니다.</p>
      <ul><li>AI 촬영지 조사</li><li>촬영 위치와 각도, 렌즈 정보와 촬영 시간 제공</li></ul>
      <p><a href="https://github.com/seen02/geo-project"><b>GitHub ↗</b></a></p>
    </td>
  </tr>
  <tr>
    <td width="44%" align="center" valign="middle">
      <a href="https://github.com/seen02/Workhub"><img src="./assets/projects/workhub.png" width="100%" alt="Workhub 대표 화면"></a>
    </td>
    <td valign="middle">
      <h3>Workhub</h3>
      <p><b>회의록에서 바로 업무를 만들고,<br>진행까지 한곳에서 관리하는 사내 업무 관리 도구</b></p>
      <p>문서 도구 안에서 회의록 문장을 끌어 업무로 등록하고,<br>칸반과 진행 통계로 관리합니다.<br>메신저에 한 줄로 보고하면 문서까지 반영됩니다.</p>
      <ul><li>직원 200명 대상 사내 운영</li><li>문서 도구(Outline) 도입 제안과 코드 수정</li><li>온프레미스 AI</li></ul>
      <p><a href="https://github.com/seen02/Workhub"><b>GitHub ↗</b></a></p>
    </td>
  </tr>
  <tr>
    <td width="44%" align="center" valign="middle">
      <a href="https://github.com/kyjglobal/reproloop"><img src="./assets/projects/reproloop.png" width="100%" alt="ReproLoop 대표 화면"></a>
    </td>
    <td valign="middle">
      <h3>ReproLoop</h3>
      <p><b>게임 버그 제보를 재현·수정하고,<br>고친 빌드를 제보자에게 알려 주는 플레이테스트 도구</b></p>
      <p>Discord로 받은 게임 버그 제보를 재현하고 수정한 뒤,<br>어떤 빌드에서 고쳤는지 제보한 사람에게 알려 줍니다.</p>
      <ul><li>외부 포트 0개로 설치되는 내부망 구조</li><li>중복 제보를 묶어도 알림은 한 사람에게 한 번</li></ul>
      <p><a href="https://github.com/kyjglobal/reproloop"><b>GitHub ↗</b></a></p>
    </td>
  </tr>
</table>

[이메일](mailto:utreal2394@gmail.com)
