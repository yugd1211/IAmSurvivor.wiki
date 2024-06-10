# AchieveCondition : ChildClass of ASubject

AchieveCondition 은 방문자 패턴을 사용했습니다.  
방문자 패턴의 이점은 객체의 구조와 그 구조를 이루는 요소들과 작업을 독립적으로 분리하고 변경할 수 있습니다.  
업적의 경우 아직 어떤 업적들을 만들지, 어떤 조건들이 필요할지, 어떻게 확인할

업적 조건달성을 확인하기위한 작업과 업적 조건자체를 확인하기위한 작업, 업적 조건 자체도 많이 추가될것이기 때문에

```
public abstract class AchieveCondition : ASubject
```

