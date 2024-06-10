# Achieve: ChildClass of AObserver

```
public class Achieve : AObserver
```

Achieve는 업적을 위한 클래스로, 업적의 이름, 설명, 업적 달성 조건들(AchieveCondition), 그리고 업적 달성 후 호출할 액션들을 멤버 변수로 포함하고 있습니다.
Achieve는 AchieveCondition을 감시하며, 모든 조건이 만족되면 이를 알리고, JSON 파일에 해당 업적을 저장합니다.  

## Observer를 상속하는 이유

Achieve는 한개 이상의 AchieveCondition들을 감시해야 합니다. 이를 Update나 Coroutine에서 감지 하기에는 한번의 순간을 위해 불필요하게 많이 확인하는 것 같아 Observer를 상속받아 Subject에 등록함으로써, Subject에 변화에 따라 확인하는 방식으로 바꾸었습니다.  

AchieveCondition들을 Achieve의 List에 추가하면서 AchieveCondition에 Achieve를 등록하게됩니다. AchieveCondition의 조건이 달성하게되면, 이를 Achieve에 알리게 되고 Achieve는 모든 조건들이 달성되었는지 확인합니다. 모든 조건이 달성되었다면, 이를 Json파일에 저장하고 AchieveManager에게 알리고 등록된 액션들을 호출하게 됩니다.  

## public 메서드

```
public void AddCondition(AchieveCondition achieveCondition);
public void RemoveCondition(AchieveCondition achieveCondition);
public bool CheckCondition();
public override void Notify(ASubject subject);
```

### AddCondition & RemoveCondition

달성 조건인 AchieveCondition들을 List<AchieveCondition> _conditions에 추가, 제거 하기 위한 메서드들입니다.

```
public void AddCondition(AchieveCondition achieveCondition)
{
    Conditions.Add(achieveCondition);
    achieveCondition.Attach(this);
}

public void RemoveCondition(AchieveCondition achieveCondition)
{
    Conditions.Remove(achieveCondition);
}
```

### CheckCondition

모든 컨디션들의 조건달성이 됐는지 확인하는 함수입니다.

```
public bool CheckCondition()
{
    for (int i = 0; i < _conditions.Count; i++)
    {
        AchieveCondition item = _conditions[i];
        if (!item.Accept(_checker))
            return false;
    }
    return true;
}
```

### Notify

SObserver의 virtual 메서드로 override하여 사용했습니다. 등록한 Subject의 상태변화가 감지되면 이를 알릴때 호출되는 메서드로, AchieveCondition의 조건달성시 호출합니다.  

```
public override void Notify(ASubject subject)
{
    AchieveManager achieveManager = AchieveManager.Instance;
    if (!CheckCondition())
        return;
    ConditionsMetAction?.Invoke();
    Achieve achieve = achieveManager.AddAchieveToUnlockList(this);
    if (achieve != null)
    {
        achieveManager.ProgressNotify(achieve);
        int[] acheiveIds = new int[achieveManager.UnlockAchieves.Count];
        for (int i = 0; i < achieveManager.UnlockAchieves.Count; i++)
        {
            acheiveIds[i] = achieveManager.UnlockAchieves.ElementAt(i).Key;
        }
        DataManager.SaveUnlockAchieves(acheiveIds);
    }
}
```


