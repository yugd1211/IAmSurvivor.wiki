# PoolManager

```
public class PoolManager : Singleton<PoolManager>
```

PoolManager 클래스는 오브젝트 풀링 기법을 사용하여 풀(Pool)을 관리하는 매니저입니다.  
이 클래스는 싱글톤 패턴으로 구성되어 있으며 ObjectPool은 이중 딕셔너리(Dictionary<Type, Dictionary<int, object>>)를 사용하여 데이터를 저장하고 관리합니다.  


```
Dictionary<Type, Dictionary<int, object>> _poolDic
```

외부 딕셔너리의 키를 Type으로 설정한 이유는 Create 및 Get 함수 호출 시 제네릭 타입을 사용하여 해당 클래스 타입을 키로 활용할 수 있게 하기 위함입니다.  
내부 딕셔너리의 키인 int는 각 객체의 ID 역할을 합니다. 내부 딕셔너리의 값은 타입별로 저장된 객체를 참조하는 ObjectPool입니다.  
Dictionary<Type, object> 대신 Dictionary<Type, Dictionary<int, object>> 형태의 이중 딕셔너리를 사용하는 이유는 Bullet 클래스의 경우 여러 프리팹으로 구성될 수 있기 때문입니다. 이러한 프리팹을 구별하기 위해 내부 딕셔너리의 키로 int를 저장하게 되었습니다.  

## ObjectPool

```
public class ObjectPool<T> where T : Component
```

ObjectPool<T> 클래스는 제네릭 오브젝트 풀링 기법을 사용하여 오브젝트를 관리하는 클래스입니다.  
프리팹을 바탕으로 초기화된 객체 풀을 생성하고, 필요에 따라 객체를 재사용할 수 있도록 합니다.  
`where T : Component` 키워드를 붙여 T는 Component를 상속받는 타입으로 제한합니다. 이는 프리팹을 기반으로한 유니티의 게임오브젝트를 관리하기 위해서입니다.  

### Public 메서드

```
public ObjectPool(GameObject prefab, int initSize, Transform parentTransform);
public T Get();
public List<T> GetAll();
```

#### 생성자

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

#### Get & GetAll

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

### Private 메서드



## 리팩토링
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
