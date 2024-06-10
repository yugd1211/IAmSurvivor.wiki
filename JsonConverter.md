# JsonConverter : static class

```
public static class JsonConverter
```

Json 파일에 클래스를 저장, 불러오기 하기 위한 static 클래스  
멤버 변수가 따로 없고 때문에 인스턴스화해도 바뀔 만한 부분은 파일이름 뿐이기때문에 static class로 구현했습니다.  


## public 메서드

모든 클래스에 대해 처리 하기 위해 제네릭 메서드로 선언했습니다.  

```
public static void Save<T>(T objectToSave, string fileName);
public static bool Load<T>(out T objectToLoad, string fileName);
public static void DeleteJson(string fileName);
```

## private 메서드

```
private static void CreateNewFile<T>(T objectToLoad, string fileName);
```

### Save & CrerateNewFile

파일을 저장하기 위한 함수들입니다.  
클래스를 Json파일로 변환하기 위해 Newtonsoft 라이브러리의 JsonConvert을 사용했습니다.

```
public static void Save<T>(T objectToSave, string fileName)
{
    fileName = Application.dataPath + fileName;
    CreateNewFile(objectToSave, fileName);
}

private static void CreateNewFile<T>(T objectToLoad, string fileName)
{
    if (objectToLoad == null)
        objectToLoad = default;
    string jsonData = JsonConvert.SerializeObject(objectToLoad);
    File.WriteAllText(fileName, jsonData);
}
```
### Load

Load할 파일이 있다면 Save랑 똑같이 JsonConvert의 Deserialize해서 인스턴스에 담아 반환해줍니다.  
파일이 없다면 default(일반적으로 null)을 담아 반환해줍니다.

```
public static bool Load<T>(out T objectToLoad, string fileName)
{
    fileName = Application.dataPath + fileName;
    if (File.Exists(fileName))
    {
        string jsonData = File.ReadAllText(fileName);
        objectToLoad = JsonConvert.DeserializeObject<T>(jsonData);
        return true;
    }
    else
    {
        objectToLoad = default;
        return false;
    }
}
```