# Task Queue

Task Queue es un paquete independiente del resto de la aplicación. Consiste en un gestor de colas para tareas de Celery. Estas se podrán añadir a las colas, reordenar, programar, lanzar manualmente... 

## Features
- Gestionar varias colas de tareas
- Controlar el estado de las tareas
- Tareas pausables y reanudables
- Programar tareas periódicas fácilmente
- Log persistente de las tareas
- Tener plantillas de tareas ya configuradas
- Tener tareas agrupadas
- Tener tareas asociadas

## Índice de Contenidos

[[_TOC_]]

## Requisitos
- Python 3.8
- Django 3.0 o superior
- django_celery_beat 2.0.0
- Celery 4.4.2
- cron-descriptor 1.2.24
- jsonfield 3.1.0

## Instalación

Para instalar taks_queue es necesario tener una instalación habitual de [Celery](https://docs.celeryproject.org/en/latest/getting-started/first-steps-with-celery.html), que incluya un [backend para los resultados](https://docs.celeryproject.org/en/latest/userguide/configuration.html?highlight=backend#task-result-backend-settings). Para el uso de tareas programadas, será necesario configurar [Celery Beat](https://docs.celeryproject.org/en/latest/userguide/periodic-tasks.html#starting-the-scheduler). 

Se recomienda utilizar un worker para la ejecución de tareas, y otro para el celery beat.

### Django settings
- Añadir 'task_queue' a las INSTALLED_APPS de Django.
- Añadir la variable CELERY_PERIODIC_QUEUE, en la que se indicará el nombre de la cola para las tareas periódicas.

## Modelos
*task_queue.models*

### QueueTask
Representa a una tarea de Celery.
#### Estados
- CREATED
- RUNNING
- ABORTED
- ERROR
- DONE 

#### Campos
Los campos más relevantes son:
- **process_status**: Indica el [estado de la tarea](#estados)
- **priority**: Indica la prioridad de la tarea. Se utiliza para calcular su posición en la cola. Menor valor implica más prioridad.
- **log**: Archivo que contiene el log de la tarea
- **last_state**: Archivo JSON que contiene el estado de la tarea actual
- **task_name**: Nombre de la tarea
- **task_class**: Clase de la tarea
- **task_args**: Argumentos que recibirá la tarea
- **task_kwargs**: Keyword-Arguments que recibirá la tarea.

------

### TaskQueue
Representa a una cola de tareas de Celery

#### Campos
Los campos más relevantes son:
- **Name**: Nombre de la cola
- **celery_queue**: Nombre de la cola de Celery a la que se deben mandar las tareas
- **next_tasks**: ManyToMany que contiene las siguientes tareas ordenadas. Utiliza un modelo intermedio QueueTaskAtNextTasks
- **current_task**: Tarea en ejecución
- **failed_tasks**: Tareas que acabaron con errores.
- **aborted_tasks**: Tareas abortadas por el usuario
- **state_waiting_task**: Indica la tarea que se ejecutará cuando la tarea en curso guarde su estado.
- **is_consuming_stopped**: Indica si, una vez finalizada la ejecución, la cola debe seguir consumiendo tareas.

#### Métodos
Una cola posee múltiples métodos para la gestión de las tareas.

##### insert_task_by_priority
Inserta una tarea en la cola. Para el cálculo de su posición, se utiliza la prioridad.

Recibe:
- task: Tarea

##### insert_task_at_position
Inserta una tarea en una posición determina de la cola.

Recibe:
- task: Tarea
- position: Posición en la que se debe insertar

##### append_task
Inserta una tarea al final de la cola

Recibe:
- task: Tarea

##### run_task
Ejecuta una tarea. Esta ejecución puede hacerse inmediatamente, interrumpiendo la ejecución de la tarea actual, o cuando la siguiente tarea guarde su estado. Cuando la tarea en curso sea sustituida, será movida a la primera posición de las siguientes tareas, con un estado [ABORTED](#estados).

Recibe:
- task: Tarea
- wait_to_state: Boolean, False por defecto. Indica si se debe esperar a que la tarea en curso guarde su estado.

##### run_current_task
Lanza la tarea que se encuentre en el campo current_task. Normalmente no será necesario utilizar este método, salvo en casos en los que el worker no se encuentre ejecutando la tarea.

##### abort_current_task
Aborta la tarea en curso. Podrá hacerse inmediatamente o una vez guarde su estado. Además, la tarea podrá moverse a la primera posición de la lista con un estado [ABORTED](#estados) o a la lista de tareas abortadas ([aborted_tasks](#campos-1)).

**Aviso**:  
Tenga en cuenta que si la se mueve la lista de siguientes tareas y la cola está configurada para consumir tareas ([is_consuming_stopped = False](#campos-1)), **esta tarea volverá a ponerse en ejecución.**

Recibe:
- wait_to_state: Boolean, False por defecto. Indica si se debe esperar a que la tarea en curso guarde su estado o no.
- move_to_aborted: Boolean, True por defecto. Indica si la tarea debe moverse a la lista de tareas abortadas o si debe moverse a la primera posición de la lista de siguientes tareas. (Vease el aviso anterior)

##### forbid_consuming
Impide que la tarea consuma tareas de la lista de siguientes tareas.

##### allow_consuming
Permite que la tarea consuma tareas de la lista de siguientes tareas.

##### is_working
Indica si la cola está en funcionamiento actualmente.

Puede lanzar la excepción: QueueWorkerNotRunning

------

### QueueTaskTemplate
Este modelo es una plantilla de una tarea ya configurada.

#### Campos
Los campos más relevantes son:
- **task_name**: Nombre de la tarea
- **task_class**: Clase de la tarea
- **task_args**: Argumentos que recibirá la tarea
- **task_kwargs**: Keyword-Arguments que recibirá la tarea.

#### Métodos

###### append_to_queue
Añade una tarea al final de la lista de la cola indicada

Recibe:
- queue_id: Id del objeto TaskQueue en el que se debe insertar

###### insert_at_queue
Añade una tarea en la lista de siguientes tareas en base a su prioridad.

Recibe:
- queue_id: Id del objeto TaskQueue en el que se debe insertar
- priority: Prioridad de la tarea

##### run_next
Inserta la tarea en la primera posición de la lista de siguientes tareas

Recibe:
- queue_id: Id del objeto TaskQueue en el que se debe insertar


##### run_now
Ejecuta inmediatamente la tarea. Puede esperar a que la tarea en curso guarde su estado o no.

Recibe: 
- queue_id: Id del objeto TaskQueue en el que se debe ejecutar
- wait_to_state: Boolean, False por defecto. Esperar a que la tarea en curso guarde su estado.

----

### QueueTaskGroup
Agrupa a un conjunto de [QueueTaskTemplate](#QueueTaskTemplate) o de [QueueTaskGroup](#QueueTaskGroup), de forma que se pueden lanzar a la vez o programar.

Tenga en cuenta que en caso de contener grupos y templates, los grupos se añadiran antes que estas últimas.

#### Campos:
Los campos más relevantes son:
- **name**: Nombre del grupo
- **group_groups**: QueueTaskGroup ordenados
- **group_tasks**: QueueTaskTemplate ordenados
- **priority**: Prioridad que se usará para insertar las tareas


#### Métodos

###### append_to_queue
Añade las tareas al final de la lista de la cola indicada

Recibe:
- queue_id: Id del objeto TaskQueue en el que se debe insertar

###### insert_at_queue
Añade las tareas en la lista de siguientes tareas en base a su prioridad.

Recibe:
- queue_id: Id del objeto TaskQueue en el que se debe insertar
- priority: Prioridad de la tareas

##### run_next
Inserta las tareas en la primera posición de la lista de siguientes tareas

Recibe:
- queue_id: Id del objeto TaskQueue en el que se debe insertar

##### run_now
Ejecuta inmediatamente la primera tarea y añade el resto al principio de la lista. Puede esperar a que la tarea en curso guarde su estado o no.

Recibe: 
- queue_id: Id del objeto TaskQueue en el que se debe ejecutar
- wait_to_state: Boolean, False por defecto. Esperar a que la tarea en curso guarde su estado.

----

### ScheduledQueueTaskGroup
Programa la ejecución periódica de un grupo de tareas

#### Campos
Los campos más relevantes son:
-**task_group**: [QueueTaskGroup](#QueueTaskGroup) que se ejecutará
-**queue**: [TaskQueue](#TaskQueue) en la que se ejecutará
-**priority**: Prioridad que tendrán por defecto las tareas
-**operation_type**: Tipo de operación que se utilizará para añadir las tareas. Pueden ser: Añadir al final de la lista, Insertar por prioridad, Insertar al princpio de la lista, Ejecutar cuando la siguiente tarea guarde su estado, ejecutar inmediatamente.
-**crontab_schedule**: [CrontabSchedule](https://django-celery-beat.readthedocs.io/en/latest/reference/django-celery-beat.models.html#django_celery_beat.models.CrontabSchedule) que define cuando se ejecutará el grupo.
-**disabled**: Boolean. Indica si el grupo se debe ejecutar o no.

#### Métodos

##### run
Ejecuta la tarea, en base al grupo de tareas definidos, la prioridad, y el tipo de operación

##### get_cron_description
Devuelve la descripción del campo crontab_schedule en lenguaje humano.


## Tareas
*task_queue.tasks*

### Tareas Proporcionadas
#### check_queues
Esta tarea comprueba que las colas están funcionando y su estado es coherente. Se recomienda añadir esta tarea como periódica.

Un ejemplo de configuración podría ser:

*settings.py*
```
CELERY_BEAT_SCHEDULE = {
    'check-queues': {
        'task': 'task_queue.tasks.check_queues',
        'schedule': crontab(),  # Every minute
        'options': {'queue': CELERY_PERIODIC_QUEUE}
    }
}
```

### Tareas Abstractas
Estas son las tareas utilizadas para crear nuevas tareas.


#### AbstractBaseQueueTask
Proporciona los atributos y métodos básicos de BaseQueueTask. Puede ser utilizada para crear mixins de Tareas que Hereden de BaseQueueTask. Por ejemplo, para crear una clase que añada un método común a varias tareas. 

#### Atributos
- default_priority
- state

#### Métodos:

##### log
Añade un mensaje tanto al log del worker como al log del objeto QueueTask, si este existe.

Recibe:
- msg: Mensaje a escribir.
- mode: Puede ser INFO, WARNING o ERROR

##### raise_error
Atajo que añadirá un mensaje de error al log y lanzará una excepción [TaskError](#TaskError), deteniendo la ejecución de la tarea.

Recibe:
- msg: Mensaje de error

##### from_state
Carga una variable desde el estado de la aplicación

Recibe:
- prop: Nombre de la variable
- default: None por defecto. Valor que se devolverá si la variable no existe en el estado.

##### save_state
Guarda variables en el estado de la aplicación

Recibe:
- **state: Keyword-arguments con las variables a guardar.

##### on_error
Se ejecuta cuando se produce un error.

#### BaseQueueTask
Toda nueva tarea que se quiera utilizar con este paquete debe heredar de esta clase. Esta, a su vez, hereda de [AbortableTask](https://docs.celeryproject.org/en/latest/reference/celery.contrib.abortable.html#abortable-tasks-overview)

#### Atributos
- task_name: Nombre genérico de la tarea
- task_str: Nombre específico de una tarea. Se pueden incluir parámetros del método handle para reemplazarlos por su valor.
- task_description: Descripción de la tarea

Ejemplo:  
```
task_name = 'Sum two integers'
task_str = 'Sum {int1} and {int2}'  # int1 and int2 will be replaced
task_description = 'Sum two integers and print the result'
```

##### Métodos sobreescribibles
###### handle
Este método debe ser sobreescrito. Contendrá la ejecución de la tarea. **Siempre debe recibir** `**kwargs`

###### get_form_fields (@classmethod)
Devuelve un diccionario que contiene los [Django Form Fields](https://docs.djangoproject.com/en/3.0/ref/forms/fields/) que se utilizan para configurar esta tarea. Las claves del diccionario serán pasadas a la función handle como argumentos , si son required, y como kwargs si no lo son.

Este método se utiliza principalmente en las [Admin Custom Views](#admin-custom-views).


###### clean_form (@classmethod)
Se utiliza para implementar validación extra al formulario con los campos definidos en [get_form_fields](#get_form_fields). **Siempre debe devolver el objeto cleaned_data**

Este método se utiliza principalmente en las [Admin Custom Views](#admin-custom-views).

Recibe:  
- cleaned_data: Valores del formulario validados.

#### Métodos (@classmethod) para lanzar la tarea

** NOTA MUY IMPORTANTE **:
Si se quiere lanzar una QueueTask ya existente, entre los kwargs debe incluirse existing_id='pk_del_objeto_queue_task'

##### insert_at_queue
Inserta la tarea en la cola por prioridad

Recibe:
- *args: Argumentos que se pasarán a la función [handle](#handle)
- queue_id: Cola en la que se añadirá la tarea
- priority: Prioridad con las que se insertarán
- **kwargs: Keyword-arguments que se pasarán a la función [handle](#handle)

##### append_to_queue
Añade la tarea al final de la cola

Recibe:
- *args: Argumentos que se pasarán a la función [handle](#handle)
- queue_id: Cola en la que se añadirá la tarea
- **kwargs: Keyword-arguments que se pasarán a la función [handle](#handle)


##### run_next
Añade la tarea al princpio de la cola

Recibe:
- *args: Argumentos que se pasarán a la función [handle](#handle)
- queue_id: Cola en la que se añadirá la tarea
- **kwargs: Keyword-arguments que se pasarán a la función [handle](#handle)

##### run_now
Ejecuta la tarean inmediatamente. Puede o no esperar a que la tarea actual guarde su estado.

Recibe:
- *args: Argumentos que se pasarán a la función [handle](#handle)
- wait_to_state: False por defecto. Esperar a que la tarea actual guarde su estado o no.
- queue_id: Cola en la que se añadirá la tarea
- **kwargs: Keyword-arguments que se pasarán a la función [handle](#handle)


#### BaseQueueMultipleTask
Hereda de BaseQueueTask
Esta clase se utiliza para crear una tarea que ejecute otras tareas. Es útil cuando hay múltiples tareas que reciben los mismo paramétros y se deben ejecutar seguidas. Cuando esta tarea se ejecute, creará las tareas definidas en la posición exacta y en el orden definido.

Atributos:  
- tasks: Lista que contiene las clases de las tareas que se deben crear.

Ejemplo:  
- Supongamos un escenario en el que tenemos tres tareas. A, B, y C. Ambas reciben un parámetro común, un número entero. La configuración de nuestra BaseQueueMultipleTask, a la que llamaremos D sería así:
```
class D(BaseQueueMultipleTask):
   tasks = [TaskUno, TaskDos, TaskTres]
```

Y para ejecutarla se haría así:
`D.append_to_queue(3, 5, queue_id='<pk_task_queue>')  # Arg: 3 Arg: 5, enteros que reciben TaskUno, TaskDos, TaskTres`

Cuando esta tarea se ejecute, se crearán tres tareas TaskUno, TaskDos, TaskTres que recibirian los parámetros 3 y 5.

##### Sobreescribiendo los parámetros
A veces, puede ser que para ciertas tareas se necesite pasar menos parámetros, o directamente unos parámetros diferentes.

Para poder conseguir esto, se debe crear un método que siga la siguiente nomenclatura:
`def args_kwargs_<NombreDeLaTarea>(*args, **kwargs)`

Y que devuelva una tupla cuyo primer elemento sea una lista de argumentos (args), y su segundo un diccionario (kwargs)

Por ejemplo, supongamos que en el ejemplo anterior, necesitamos que la tarea TaskDos solo reciba el 3, y no reciba el 5. Habría que crear la siguiente función en D:

```
class D(BaseQueueMultipleTask):
   tasks = [TaskUno, TaskDos, TaskTres]

   def args_kwargs_TaskDos(num1, num2, **kwargs):
        return (num1, ), kwargs
```
 
## Excepciones
Las excepciones que proporciona la aplicación son las siguientes

### TaskAbortedException
Se lanza cuando una tarea ha sido abortada.

### CurrentTaskNoneException
Se lanza cuando se utiliza el método [run_current_task](#run_current_task) y current_task es None.

### TaskError
Se lanza cuando la tarea registra un error

### QueueWorkerNotRunning
Se lanza cuando, al comprobar el estado de una cola con [is_working](#is_working), el worker no está funcionando.


## Señales
*task_queue.signals*

### task_done
Esta señal se lanza cuando una [tarea](#QueueTask) cambia su estado a DONE

Envía lo parametros:
- sender: Clase desde la que se manda
- instance: Tarea que ha sido completada


## Log
*task_queue.log*

Los código de log del paquete son los siguientes:
- LOG_TASK_START_CODE = 'QT001'
- LOG_ABORTED_CODE = 'QT002'
- LOG_EXCEPTION_CODE = 'QT003'
- LOG_INNER_TASK_CREATED = 'QT004'

## Admin Custom Views
*task_queue.admin_custom_views*

Para facilitar la vida al programador, se incluyen unas vistas que se integran en el admin.

### Vistas

#### TaskLauncherView
Esta vista se utiliza para configurar y lanzar una tarea. 

#### CreateTaskTemplateView
Esta vista se utiliza para crear un objeto [QueueTaskTemplate](#QueueTaskTemplate).

#### LaunchTaskTemplateView
Esta vista se utiliza para lanzar una tarea a partir de una [QueueTaskTemplate](#QueueTaskTemplate).

#### LaunchTaskGroupView
Esta vista se utiliza para lanza un [QueueTaskGroup](#QueueTaskGroup)

### URLs
*task_queue.admin_urls*
En el paquete se incluyen una serie de URLs recomendadas para las vistas anteriores. Se deben incluir dentro de la URL del admin.