# ObjectPool


ObjectPool<T> 클래스는 제네릭 오브젝트 풀링 기법을 사용하여 오브젝트를 관리하는 클래스입니다.  
프리팹을 바탕으로 초기화된 객체 풀을 생성하고, 필요에 따라 객체를 재사용할 수 있도록 합니다.  
`where T : Component` 키워드를 붙여 T는 Component를 상속받는 타입으로 제한합니다. 이는 프리팹을 기반으로한 유니티의 게임오브젝트를 관리하기 위해서입니다.  


<img width="700" src="https://github.com/user-attachments/assets/d0577cac-0960-4cfc-8ad7-701668e71b1c">  

## Public 메서드

```
public ObjectPool(GameObject prefab, int initSize, Transform parentTransform);
public T Get();
public List<T> GetAll();
public void DisableAll();
public void DestroyAll();
```

### 생성자

```
public ObjectPool(GameObject prefab, int initSize, Transform parentTransform)
{
    _currPos = 0;
    _prefab = prefab;
    _parentTransform = parentTransform;
    _pool = new List<T>();

    for (int i = 0; i < initSize; i++)
        AddObject();
}
```
생성자에서는 프리팹과 초기 풀 크기, 부모 트랜스폼을 받아 객체 풀을 초기화합니다. 초기화시 initSize 만큼 객체를 미리 생성하여 풀에 추가합니다.  

### Get & GetAll

```
public T Get()
{
    if (_currPos >= _pool.Count)
        _currPos = 0;
    for (; _currPos < _pool.Count; _currPos++)
    {
        if (_pool[_currPos].gameObject.activeSelf)
            continue;
        _pool[_currPos].gameObject.SetActive(true);
        return _pool[_currPos++];
    }
    AddObject();
    _pool[_currPos].gameObject.SetActive(true);
    return _pool[_currPos++];
}

public List<T> GetAll()
{
    return _pool;
}
```

Get 함수는 풀에서 비활성화된 객체를 찾아 활성화하여 반환합니다. 만약 모든 객체가 활성화되어 있다면 새로운 객체를 생성하여 풀에 추가하고 반환합니다.  

### DisableAll & DestroyAll

```
public void DisableAll()
{
    foreach (T item in _pool)
        item.gameObject.SetActive(false);
}
public void DestroyAll()
{
    foreach (T item in _pool)
        Object.Destroy(item.gameObject);
    _pool.Clear();
}
```
이 메서드는 풀에 있는 모든 객체를 파괴하고 리스트를 비웁니다. 오브젝트 풀링의 이론상, 객체를 파괴하는 것은 풀을 완전히 정리하고 모든 리소스를 해제하기 위함입니다.  
객체를 파괴한 후 리스트를 비우는 이유는 리스트가 이미 파괴된 객체를 참조하고 있지 않도록 하기 위함입니다.