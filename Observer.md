아래의 두 추상 클래스는 옵저버 패턴을 구현하기 위한 추상 클래스들입니다.  
옵저버 패턴은 대상자(Subject)의 상태변화를 관찰자(Observer)에게 통지하면 관찰자는 알림을 받아 상태변화에 따른 조치를 하는 행동 패턴입니다.

<img width="500" src="https://github.com/user-attachments/assets/922ffde4-6830-4734-89c2-c86904255287">  

# AObserver : abstract class

AObserver 클래스는 Notify 추상 메서드를 포함하고 있으며, 이 메서드는 대상 객체(ASubject)로부터 상태 변화를 통지받을 때 호출됩니다.


대상자의 상태변화가 감지되어 통지할때 관찰자의 Notify함수를 호출합니다. 이 때 AObserver를 상속받은 클래스는 Notify를 override해서 원하는 행동을 실행하면됩니다.

```
public abstract void Notify(ASubject subject);
```


# ASubject : abstract class

ASubject 클래스는 관찰자를 관리하기 위한 메서드(Attach, Detach, ObserverCount)와 관찰자에게 변화를 알리는 NotifyObservers 메서드를 포함하고 있습니다.  NotifyObservers 메서드 내에서는 관찰자 목록을 순회하며 각 관찰자의 Notify 메서드를 호출합니다

```
public abstract class ASubject
```

## 멤버 변수

```
private readonly List<AObserver> _observers = new List<AObserver>();
```
대상자인 자신에게 등록한 관찰자들을 List로 관리합니다.

## 메서드

### Attach & Detach

관찰자를 대상자에 등록하고 해제하는 메서드입니다.

```
public void Attach(AObserver observer)
{
    _observers.Add(observer);
}

public void Detach(AObserver observer)
{ 
    _observers.Remove(observer);
}
```

### NotifyObservers

대상자에 등록된 관찰자들에게 통지하는 메서드입니다.
observersSnapshot을 선언하는 이유는 관찰자 목록을 순회하는 중에 관찰자 목록이 변경될 수 있으므로, 오류를 방지하기 위해 실제 순회는 관찰자 목록의 스냅샷을 사용하여 진행합니다.

```
protected void NotifyObservers()
{
    List<AObserver> observersSnapshot = new List<AObserver>(_observers);
    foreach (AObserver observer in observersSnapshot)
    {
        observer.Notify(this);
    }
}
```
