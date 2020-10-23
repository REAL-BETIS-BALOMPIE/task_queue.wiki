En esta guía se explica como crear una tarea que pueda ser usada por [Task Queue](/Task-Queue).

1. **Crear una clase que herede de BaseQueueTask y definir sus atributos.**  

Vamos a crear una tarea que sume los enteros que existen en un rango

```
from task_queue.tasks import BaseQueueTask

class SumRangeTask(BaseQueueTask):
    task_name = 'Sum the values in a range'
    task_str = 'Sum the values in range({range_start}, {range_end}). Print result: {print_result}'
    task_description = 'Sum a range and, if applies, print the result
```

2. **Definir el método handle.**  

Aqui definimos la funcionalidad. Utilizaremos el estado de la tarea para guardar el resultado calculado. Así, si la tarea aborta por algun motivo, se podrá reanudar desde el último estado guardado.

```
class SumRangeTask(BaseQueueTask):
   ...

   def handle(self, range_start, range_end, print_result=False, **kwargs):
      res = self.from_state('res', 0)
      range_start = self.from_state('range_start', range_start)

      for i in range(range_start, range_end):
        res += i
        self.save_state(res=res, range_start=(i+1))

      if print_result:
         print(res)
```

3. **Registrar la tarea**  

El último paso es registrar la tarea para que celery pueda ejecutarla

```
from celery import current_app as celery_app

class SumRangeTask(BaseQueueTask):
    ...

celery_app.register_task(SumRangeTask())
```

4. (Opcional) **Definir FormFields y validación.**

En este paso se puede definir los form fields que se utilizarán en las [Admin Custom Views](#admin-custom-views) y validar que los datos son correctos.

```
from django import forms

class SumRangeTask(BaseQueueTask):
    ...
    @classmethod
    def get_form_fields(cls):
       return {
          'range_start': forms.IntegerField(
              label='Range Start',
              initial=0
          ),
          'range_end': forms.IntegerField(
              label='Range End',
              initial=1000
          ),
          'print_result': forms.BooleanField(
              help_text='If set, the result will be print',
              required=False
           )
       }

     @classmethod
     def clean_form(cls, cleaned_data):
         if cleaned_data['range_end'] < cleaned_data['range_start']:
             raise forms.ValidationError('Range start cant be smaller than range end')
         return cleaned_data
```