# Singleton : abstract class
```
public abstract class Singleton<T> : MonoBehaviour where T : MonoBehaviour
```

Singleton 클래스는 상속을 통해 사용되는 추상 클래스로, 제네릭한 싱글톤 패턴을 구현했습니다.  
주된 기능은 해당 클래스를 싱글톤 패턴에 따라 단 하나의 인스턴스로 존재하게 하는 것입니다. 또한, 이 클래스는 Unity의 DontDestroyOnLoad 기능을 사용하여 씬 전환 시에도 파괴되지 않는 인스턴스를 생성합니다.  
추상 클래스로 구현한 이유는 상속받는 자식 클래스가 Awake 메서드에서 초기화할 수 있도록 하기 위해 AwakeInit 메서드를 가상 메서드로 제공하기 위함입니다.

### 인스턴스 생성 및 관리  
Singleton<T> 클래스는 제네릭 타입 T를 사용하여 특정 타입의 싱글톤 인스턴스를 관리합니다. Instance 프로퍼티를 통해 인스턴스에 접근할 수 있으며, 인스턴스가 존재하지 않을 경우 자동으로 생성됩니다. 하나의 인스턴스로 만들기 위해 static 키워드를 사용했습니다.
```
private static T _instance;
public static T Instance
{
    get
    {
        if (_instance)
            return _instance;

        _instance = (T)FindObjectOfType(typeof(T));
        if (_instance)
            return _instance;

        GameObject obj = new GameObject(typeof(T).Name, typeof(T));
        _instance = obj.GetComponent<T>();
        return _instance;
    }
}
```

## Awake & AwakeInit  

Awake는 객체가 인스턴스될때 호출되는 생성자와도 같은 함수이기 때문에 여기서 기존에 존재하는 instance가 있는지 없는지를 판단합니다.  
싱글톤 패턴은 단 하나의 인스턴스만을 가지기 때문에, 이미 인스턴스가 있을경우 새롭게 생성되는 인스턴스는 파괴합니다.  
처음 생성된 인스턴스는 씬이동시에도 파괴되지 않게 DontDestroyOnLoad 객체로 만들어줍니다.  

자식 클래스가 Awake 메서드에서 초기화가 필요할때는 AwakeInit을 override해서 사용하면 됩니다.
```
public void Awake()
{
    if (_instance != null && _instance != this)
    {
        Destroy(gameObject);
        return;
    }
    DontDestroyOnLoad(gameObject);
    AwakeInit();
}

protected virtual void AwakeInit()
{
}
```