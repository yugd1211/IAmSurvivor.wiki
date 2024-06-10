visitor 패턴은 객체 구조와 기능을 분리하여 유지보수성과 확장성을 높이는 데 유용합니다.  

visiitor 패턴을 채용한 이유는 Achieve의 조건(AchieveCondition)의 경우, 하나의 Achieve에 대해 원하는 것이 있으면 모든 조건에 대해 똑같은 것을 원할 것이다.  
예를 들어 Achieve가 해금됐는지를 확인하기 위해서는 모든 조건들에 대해 조건이 만족되었는지를 확인하는 visitor를 만들면 될것이고,  
Achieve의 진행도를 보기 위한 탭이 필요할때는 모든 조건들의 도달점과 현재진행도를 확인하는 visitor를 만들면 될것이다.  

# Visitor