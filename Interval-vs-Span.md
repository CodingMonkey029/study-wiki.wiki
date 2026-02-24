## interval

- 어떤 질문에 대한 답으로 쓰이냐?:  
    From when to when?

- 의미: 시작과 끝이 명확한 '시간 구간' 자체.  
          = a time period with start and end  
- 형태: [start, end], from A to B
- 뉘앙스: 정확·수학적·중립
- 사용처: 스케줄링, 수학, 컴퓨터 과학

- TYPICAL_SENTENCE:
  - The interval between 10:00 and 11:00.
  - Check every 5-second interval.

- NOTE: 
      가장 ‘표준적인 기술 용어’
        → 규칙·계산·겹침 판단에 최적
        
 📌  중요

- VEVENT = interval only   
    interval = [ DTSTART, DTEND )  
              or  
             = [ DTSTART, DTSTART+DURATION ) **이거 span 아님.**

- merge, union, length 등 계산 대상은 interval이라는 표현 사용.