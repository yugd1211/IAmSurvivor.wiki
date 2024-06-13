# AchieveCondition : ChildClass of ASubject

```
public abstract class AchieveCondition : ASubject
```

<details>

<summary><strong>추후 리팩토링할 내용</strong></summary>
방문자 패턴의 사용이유는 요소와 작업를 분리하고 쉽게 추가, 수정할 수 있는 유연함 때문에 채택했지만, 처음 적용해본은 패턴이고 처음 생각했던 것과는 다른식으로 진행되어왔기 때문에 리팩토링이 필요하다 생각합니다.   
 
리팩토링 해야되겠다고 생각한 부분은 다음과 같습니다.  
1. 추가와 수정이 쉬운 부분은 요소쪽이 아니라 작업을 수행하는 로직에 해당하는 부분이 쉽습니다. 물론 작업의 추가와 수정이 간편해진것은 사실이지만, 요소의 추가가 더 많아질 것이기 때문에 요소의 추가 수정이 더 쉽운 방식이 좋을 것 같습니다.  
3. AchiveCondition을 처음 설계할때는 옵저버패턴과 같이 내부적으로 감시할 객체를 실시간으로 감시하는게 아니라 상태변화에 따라 AchiveCondition의 내부 값을 변경하고 특정 수치를 넘어서면 조건 달성과 함께 Achieve에게 알리는 방식으로 만들고자했습니다. 이와 같은 생각에 방문자 패턴을 조합해서 만들어봤는데, 만들고보니 요소는 너무 비대해지고 역할에 비해 너무 많은 일을 하게되었고 방문자의 로직은 단순 비교하는 등의 너무 빈약해졌습니다.  

</details>

AchieveCondition는 방문자 패턴과 옵저버패턴을 사용했습니다.  

## Subject를 상속하는 이유

업적조건에 해당하는 객체이기 때문에 업적조건이 만족되었을때 Achive에게 알려야 되기 때문에 ASubject를 상속받아, 모든 조건이 만족되었을때 AObserver를 상속받은 Achive에게 통지합니
다.  

## 방문자 패턴의 사용 이유
방문자 패턴의 이점은 객체의 구조와 그 구조를 이루는 요소들과 작업을 독립적으로 분리하고 변경할 수 있습니다.  
방문자 패턴을 사용한 이유는 업적의 경우 아직 어떤 업적들을 만들지, 어떤 조건들이 필요할지, 업적 조건달성을 확인하기위한 작업과 업적 조건자체를 확인하기위한 작업은 어떻게 만들지 여러 게임들의 업적들을 보면 수많은 업적들과 그 내용이 너무나도 다르기 때문에, 수정과 추가가 쉽게끔 만들고 싶었기 때문에 방문자 패턴을 적용해보고자 했습니다.  

## public 메서드

```
public abstract bool Accept(IConditionVisitor visitor);
```

Visitor 패턴에서 AchieveCondition은 요소(Element)에 해당하므로 Visitor가 이를 방문하기 위한 메서드인 Accept를 선언해야 합니다.  
이때 Accept를 추상 메서드로 선언하는 이유는 다형성 때문입니다. AchieveCondition을 상속받은 객체들의 Accept 구현을 살펴보면 모두 동일합니다. 그럼에도 부모 클래스인 AchieveCondition이 구현하지 않고 abstact 메서드로 선언하여 자식 클래스에게 구현을 위임한 이유는, 구체적인 객체를 판별하기 위해 동적 바인딩된 메서드를 사용하기 위해서입니다.  
만약 요소(Element)에서 구현했다면, Visitor는 정적 바인딩된 요소(Element)의 Accept를 호출하게 되고, 각각의 요소들의 Accept를 호출하더라도 Visit(Element element) 메서드가 호출될 것입니다. 그러나 Accept를 자식 클래스에서 구현한다면, Accept 메서드는 자식 클래스에 의해 동적 바인딩되어 자식 클래스의 Accept가 호출됩니다. 이로 인해 Visitor는 Visit(Element element)가 아닌 Visit(Kill kill), Visit(Hit hit) 등 구체적인 메서드를 호출하게 됩니다.  

# Kill : AchieveCondition

## public 변수

```
public readonly ObserverKill OKill;
public readonly SubjectKill SKill;
```

## public 메서드

메서드는 public 생성자 하나와 Accept 메서드 하나밖에 없습니다.  
왜냐하면 Element는 데이터를 보유하거나 상태를 유지하는 역할이기 때문에 생성자에서 데이터를 주입하고, Accept 구현뿐입니다.  

```
public Kill(EnemyType type, int id, int killCount, SubjectKill attachKill);
public override bool Accept(IConditionVisitor visitor);
```

### 생성자

생성자에서 변수들을 주입해줍니다.
attachKill은 SubjectKill로 현재는 게임매니저의 kill, totalKill을 참조하게됩니다. 해당 스테이지에서의 killCount이거나 플레이어 통계에서의 killCount중 하나일 것입니다.  
해당 SubjectKill에 attach하고 목표킬수에 도달하면 호출하는 OKill.Action에 NotifyObservers를 등록하여 Achieve에게 통지하게됩니다.  

```
public Kill(EnemyType type, int id, int killCount, SubjectKill attachKill)
{
    EnemyType = type;
    ID = id;
    SKill = attachKill;
    OKill = new ObserverKill(killCount);
    if (SKill.Count >= OKill.GoalCount)
        return;
    attachKill.Attach(OKill);
    OKill.Action += () =>
    {
        NotifyObservers();
        attachKill.Detach(OKill);
    };
}
```

### Accept

AchieveCondition를 상속받는 모든 객체의 Accept의 구현은 똑같습니다.  

```
public override bool Accept(IConditionVisitor visitor)
{
    return visitor.Visit(this);
}
```
