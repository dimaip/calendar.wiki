```
# Заголовок 1 уровня
```


```
## Заголовок 2 уровня
```

```
### Заголовок 3 уровня
```

```
**красный текст**
```

```
~~1~~ Номер стиха, красный вверху
```

```
> Мелкий текст
> Все еще мелкий текст
```

```
`Мелкий текст` внутри строки
```

```
Просто параграф.

Чтобы начать новый параграф, нужно оставить пустую строку. Параграф будет с красной строки.
```

```
Чтобы сделать перенос строки,  
в конце строки нужно оставить два пробела
```

![image](https://user-images.githubusercontent.com/837032/80988430-2fd6a700-8e3c-11ea-85b0-a2e0c36e4f42.png)

```
import Tooltip from 'components/Tooltip/Tooltip';

Вот тут будет сноска <Tooltip>А это содержимое сноски</Tooltip>
```

# Импорт других mdx файлов

```
import MdxLoader from 'containers/Service/Texts/MdxLoader';

<MdxLoader src="Liturgies/Katekhumen/Antifon3/Antifon3" lang={props.lang} />
```

В папке `Liturgies/Katekhumen/Antifon3` должны быть файлы для всех языков: `Antifon3.ru.mdx`, `Antifon3.csj.mdx` и т.п.