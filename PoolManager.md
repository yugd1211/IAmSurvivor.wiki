# PoolManager

PoolManager 클래스는 오브젝트 풀링 기법을 사용하여 풀(Pool)을 관리하는 매니저입니다.  
이 클래스는 싱글톤 패턴으로 구성되어 있으며 [ObjectPool](https://github.com/yugd1211/IAmSurvivor/wiki/ObjectPool)은 이중 딕셔너리(Dictionary<Type, Dictionary<int, object>>)를 사용하여 데이터를 저장하고 관리합니다.    

<img width="500" src="https://github.com/user-attachments/assets/268a4ce3-8a3e-407f-81bc-0a2a0bd0fc9c">  

<details>
<summary><strong>이전 코드</strong></summary>

```
public class PoolManager : Singleton<PoolManager>
{
    public GameObject enemyPrefabs;
    public GameObject[] meleePrefabs;
    public GameObject[] rangePrefabs;
    public GameObject[] expPrefabs;
    public GameObject[] boxPrefabs;
    
    private List<Enemy> _enemyPools;
    private List<Bullet>[] _meleePools;
    private List<Bullet>[] _rangePools;
    private List<Exp>[] _expPools;
    private List<Box>[] _boxPools;

    protected override void AwakeInit()
    {
        _enemyPools = new List<Enemy>();
        
        _meleePools = new List<Bullet>[meleePrefabs.Length];
        for (int i = 0; i < _meleePools.Length; i++)
            _meleePools[i] = new List<Bullet>();
        
        _rangePools = new List<Bullet>[rangePrefabs.Length];
        for (int i = 0; i < _rangePools.Length; i++)
            _rangePools[i] = new List<Bullet>();
        
        _expPools = new List<Exp>[expPrefabs.Length];
        for (int i = 0; i < _expPools.Length; i++)
            _expPools[i] = new List<Exp>();
        
        _boxPools = new List<Box>[boxPrefabs.Length];
        for (int i = 0; i < _boxPools.Length; i++)
            _boxPools[i] = new List<Box>();
    }

    public void DestroyAllObjects()
    {
        foreach (var enemy in _enemyPools)
            Destroy(enemy.gameObject);
        _enemyPools.RemoveRange(0, _enemyPools.Count);
        
        foreach (var meleePool in _meleePools)
        {
            foreach (var melee in meleePool)
                Destroy(melee.gameObject);
            meleePool.RemoveRange(0, meleePool.Count);
        }
        foreach (var rangePool in _rangePools)
        {
            foreach (var range in rangePool)
                Destroy(range.gameObject);
            rangePool.RemoveRange(0, rangePool.Count);
        }
        foreach (var expPool in _expPools)
        {
            foreach (var exp in expPool)
                Destroy(exp.gameObject);
            expPool.RemoveRange(0, expPool.Count);
        }
        foreach (var boxPool in _boxPools)
        {
            foreach (var box in boxPool)
                Destroy(box.gameObject);
            boxPool.RemoveRange(0, boxPool.Count);
        }
    }

    public void DisableAllObjects()
    {
        foreach (Enemy enemy in _enemyPools)
        {
            enemy.Die(false);
        }
        foreach (List<Bullet> meleePool in _meleePools)
        {
            foreach (var melee in meleePool)
                melee.gameObject.SetActive(false);
        }
        foreach (List<Bullet> rangePool in _rangePools)
        {
            foreach (var range in rangePool)
                range.gameObject.SetActive(false);
        }
        foreach (List<Exp> expPool in _expPools)
        {
            foreach (var exp in expPool)
                exp.gameObject.SetActive(false);
        }
        foreach (List<Box> boxPool in _boxPools)
        {
            foreach (Box box in boxPool)
                box.gameObject.SetActive(false);
        }
    }

    public Enemy GetEnemy()
    {
        Enemy select = null;

        foreach (Enemy item in _enemyPools)
        {
            if (!item.gameObject.activeSelf)
            {
                select = item;
                select.gameObject.SetActive(true);
                break;
            }
        }
        if (!select)
        {
            select = Instantiate(enemyPrefabs, transform).GetComponent<Enemy>();
            _enemyPools.Add(select);
        }
        return select;
    }
    public Bullet GetMelee(int index)
    {
        Bullet select = null;

        foreach (Bullet item in _meleePools[index])
        {
            if (!item.gameObject.activeSelf)
            {
                select = item;
                select.gameObject.SetActive(true);
                break;
            }
        }
        if (!select)
        {
            select = Instantiate(meleePrefabs[index], transform).GetComponent<Bullet>();
            _meleePools[index].Add(select);
        }
        return select;
    }   
    public Bullet GetRange(int index)
    {
        Bullet select = null;

        foreach (Bullet item in _rangePools[index])
        {
            if (!item.gameObject.activeSelf)
            {
                select = item;
                select.gameObject.SetActive(true);
                break;
            }
        }
        if (!select)
        {
            select = Instantiate(rangePrefabs[index], transform).GetComponent<Bullet>();
            _rangePools[index].Add(select);
        }
        return select;
    }
    
    public Exp GetExp(int index)
    {
        Exp select = null;

        foreach (Exp item in _expPools[index])
        {
            if (!item.gameObject.activeSelf)
            {
                select = item;
                select.gameObject.SetActive(true);
                break;
            }
        }
        if (!select)
        {
            select = Instantiate(expPrefabs[index], transform).GetComponent<Exp>();
            _expPools[index].Add(select);
        }
        return select;
    }    
    public Box GetBox(int index)
    {
        Box select = null;

        foreach (Box item in _boxPools[index])
        {
            if (!item.gameObject.activeSelf)
            {
                select = item;
                select.gameObject.SetActive(true);
                break;
            }
        }
        if (!select)
        {
            select = Instantiate(boxPrefabs[index], transform).GetComponent<Box>();
            _boxPools[index].Add(select);
        }
        return select;
    }

    public List<Exp> GetAllExp(int index)
    {
        return _expPools[index];
    }
}
```

</details>








<details>
<summary><strong>리팩토링후 코드</strong></summary>

```
public class PoolManager : Singleton<PoolManager>
{
    public GameObject enemyPrefabs;
    public GameObject expPrefabs;
    public GameObject boxPrefabs;
    public GameObject[] meleePrefabs;
    public GameObject[] rangePrefabs;
    
    private readonly Dictionary<Type, Dictionary<int, object>> _poolDic = new Dictionary<Type, Dictionary<int, object>>();
    
    private void InitCreatePools()
    {
        CreatePool<Enemy>(enemyPrefabs);
        CreatePool<Exp>(expPrefabs);
        CreatePool<Box>(boxPrefabs);
        
        CreatePool<Bullet>(meleePrefabs[0], (int)Weapon.BulletType.Shovels);
        CreatePool<Bullet>(meleePrefabs[1], (int)Weapon.BulletType.Poke);
        CreatePool<Bullet>(meleePrefabs[2], (int)Weapon.BulletType.Scythe);
        CreatePool<Bullet>(rangePrefabs[0], (int)Weapon.BulletType.Sniper);
        CreatePool<Bullet>(rangePrefabs[1], (int)Weapon.BulletType.MachineGun);
        CreatePool<Bullet>(rangePrefabs[2], (int)Weapon.BulletType.Shotgun);
    }

    private void OnSceneLoaded(Scene scene, LoadSceneMode mode)
    {
        if (scene.name == "GameScene")
            InitCreatePools();
    }
    
    protected override void AwakeInit()
    {
        InitCreatePools();
        SceneManager.sceneLoaded += OnSceneLoaded;
    }

    
    public void CreatePool<T>(GameObject prefab, int id = 0) where T : Component
    {
        if (_poolDic.ContainsKey(typeof(T)))
        {
            if (_poolDic[typeof(T)].ContainsKey(id))
                return;
        }
        else
        {
            _poolDic.Add(typeof(T), new Dictionary<int, object>());
        }

        ObjectPool<T> newPool = new ObjectPool<T>(prefab, 1, transform);
        _poolDic[typeof(T)].Add(id, newPool);
    }

    public T Get<T>(int index = 0) where T : Component
    {
        if (_poolDic.ContainsKey(typeof(T)) && _poolDic[typeof(T)].TryGetValue(index, out object pool))
            return ((ObjectPool<T>)pool)?.Get();
        else
            Debug.Log($"No pool type = {typeof(T)}, index = {index}.");
        return null;
    }
    
    public List<T> GetAll<T>(int index = 0) where T : Component
    {
        if (_poolDic.ContainsKey(typeof(T)) && _poolDic[typeof(T)].TryGetValue(index, out object pool))
            return ((ObjectPool<T>)pool).GetAll();
        else
            Debug.Log($"No pool type = {typeof(T)}, index = {index}.");
        return null;
    }
    
    public void ExecuteMethodOnAllObjects(string method)
    {
        foreach (object objectPool in _poolDic.Values.SelectMany(pools => pools.Values))
            objectPool.GetType().GetMethod(method)?.Invoke(objectPool, null);
    }
}



public class ObjectPool<T> where T : Component
{
    private readonly GameObject _prefab;
    private readonly Transform _parentTransform;
    private readonly List<T> _pool;
    private int _currPos;

    public ObjectPool(GameObject prefab, int initSize, Transform parentTransform)
    {
        _currPos = 0;
        _prefab = prefab;
        _parentTransform = parentTransform;
        _pool = new List<T>();

        for (int i = 0; i < initSize; i++)
            AddObject();
    }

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

    private void AddObject()
    {
        T newObject = Object.Instantiate(_prefab, _parentTransform)?.GetComponent<T>();
        _pool.Add(newObject);
        newObject?.gameObject.SetActive(false);
    }
    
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
}

```
</details>

```
public class PoolManager : Singleton<PoolManager>
```

```
Dictionary<Type, Dictionary<int, object>> _poolDic
```

외부 딕셔너리의 키를 Type으로 설정한 이유는 Create 및 Get 함수 호출 시 제네릭 타입을 사용하여 해당 클래스 타입을 키로 활용할 수 있게 하기 위함입니다.  
내부 딕셔너리의 키인 int는 각 객체의 ID 역할을 합니다. 내부 딕셔너리의 값은 타입별로 저장된 객체를 참조하는 ObjectPool입니다.  
Dictionary<Type, object> 대신 Dictionary<Type, Dictionary<int, object>> 형태의 이중 딕셔너리를 사용하는 이유는 Bullet 클래스의 경우 여러 프리팹으로 구성될 수 있기 때문입니다. 이러한 프리팹을 구별하기 위해 내부 딕셔너리의 키로 int를 저장하게 되었습니다.  

## Public 메서드

```
public void CreatePool<T>(GameObject prefab, int id = 0) where T : Component;
public T Get<T>(int index = 0) where T : Component;
public List<T> GetAll<T>(int index = 0) where T : Component;
public void ExecuteMethodOnAllObjects(string method);
```

### CreatePool

```
public void CreatePool<T>(GameObject prefab, int id = 0) where T : Component
{
    if (_poolDic.ContainsKey(typeof(T)))
    {
        if (_poolDic[typeof(T)].ContainsKey(id))
            return;
    }
    else
    {
        _poolDic.Add(typeof(T), new Dictionary<int, object>());
    }

    ObjectPool<T> newPool = new ObjectPool<T>(prefab, 1, transform);
    _poolDic[typeof(T)].Add(id, newPool);
}
```

제네릭 메서드로 클래스의 선언과 같이 T는 Component임을 강제합니다.  
CreatePool 메서드는 오브젝트 풀을 생성하고 딕셔너리에 추가해주는 기능을 제공합니다. 인자는 해당 풀이 구성할 프리팹과 이중 딕셔너리의 내부 딕셔너리의 키에 해당하는 id로 구성되어있습니다.  
먼저 외부딕셔너리의 Key인 Type으로 해당 객체의 내부딕셔너리가 존재하는지를 확인하고, 내부딕셔너리의 Key까지 있다면 이미 생성되어있는 풀이기때문에 종료하고, 없다면 풀을 생성해줍니다.  

### Get & GetAll

```
public T Get<T>(int index = 0) where T : Component
{
    if (_poolDic.ContainsKey(typeof(T)) && _poolDic[typeof(T)].TryGetValue(index, out object pool))
        return ((ObjectPool<T>)pool)?.Get();
    else
        Debug.Log($"No pool type = {typeof(T)}, index = {index}.");
    return null;
}

public List<T> GetAll<T>(int index = 0) where T : Component
{
    if (_poolDic.ContainsKey(typeof(T)) && _poolDic[typeof(T)].TryGetValue(index, out object pool))
        return ((ObjectPool<T>)pool).GetAll();
    else
        Debug.Log($"No pool type = {typeof(T)}, index = {index}.");
    return null;
}

```

제네릭 메서드로 이전과 같이 T는 Component임을 강제합니다.  
오브젝트풀에서 오브젝트를 반환받는 메서드들입니다.  
해당 Type의 외부딕셔너리가 존재하는지 확인하고, 해당 ID의 내부딕셔너리가 존재한다면 해당 Pool 객체를 반환받게됩니다.  
내부딕셔너리의 값은 object 타입으로 저장되어 있으므로, T 타입의 오브젝트 풀로 캐스팅한 후 GetAll 메서드를 호출해야 합니다.

### ExecuteMethodOnAllObjects

```
public void ExecuteMethodOnAllObjects(string method)
{
    foreach (object objectPool in _poolDic.Values.SelectMany(pools => pools.Values))
        objectPool.GetType().GetMethod(method)?.Invoke(objectPool, null);
}
```

이 메서드는 PoolManager가 보유하고 있는 모든 오브젝트 풀에 특정 메서드를 호출하기 위해 사용됩니다. 주로 ObjectPool의 DisableAll() 또는 DestroyAll() 메서드를 호출하는 데 사용됩니다.  
이중 딕셔너리를 평면화하기 위해, 외부 딕셔너리의 값들을 컬렉션으로 변환한 후, SelectMany를 사용하여 내부 딕셔너리의 값들로 확장합니다. 이를 통해 모든 ObjectPool을 하나의 컬렉션으로 만들 수 있습니다. 이렇게 평면화된 컬렉션은 단일 반복문으로 사용할 수 있습니다.  
컬렉션의 요소는 다양한 객체의 오브젝트 풀이기 때문에, 캐스팅하여 메서드를 호출할 수 없습니다. 따라서 메서드 호출은 리플렉션을 사용하였습니다.  



## 리팩토링

기존 코드는 오브젝트 풀이 필요한 객체마다 동일한 메서드를 만들어야 하는 단점이 있었습니다. 이를 개선하기 위해, 오브젝트 풀과 메서드를 제네릭하게 관리할 수 있도록 리팩토링을 진행했습니다.  
1. ObjectPool과 PoolManager를 분리했습니다.
PoolManager: ObjectPool을 관리하는 객체입니다.  
ObjectPool: 오브젝트 풀링 기법을 사용하는 하나의 풀로, 제네릭 클래스로 구현하여 재사용성을 높였습니다.  
2. 다양한 타입의 오브젝트 풀들을 하나의 딕셔너리로 관리하도록 변경했습니다.  
Dictionary<Type, object>를 사용하여 다양한 타입의 오브젝트 풀을 저장하고, 반환 시 특정 타입으로 캐스팅합니다.  
3. 특정 풀을 관리하기 위한 모든 메서드를 제네릭 메서드로 구현했습니다.  

이와 같은 리팩토링을 통해 코드의 재사용성을 높이고, 관리의 일관성을 유지할 수 있게 되었습니다.  

