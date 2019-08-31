### Wiki for VNEngine
* Движок **VNEngine** является объектом в **PHP**.
> **По этому большинство функций указанных здесь, лучше использовать так:**

```php
$file = 'path...';  
$file = file_get_contents($file);  
$vnengine = new VNEngine($file);
$node = $vnengine->next();
if($node->text[0])
   echo $vnengine->count();
```

Продолжение следует...