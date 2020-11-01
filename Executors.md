## описание
Executor - полиморфный объект, отвечающий за исполнение данных ему заданий.
Его интерфейс имеет единственный метод - `enqueue()`:
```c++
class WmAbstractExecutor
{
public:
    virtual void enqueue(std::function<void()> task);
    virtual ~WmAbstractExecutor();
};
```
Метод `enqueue()` принимает функциональный объект `task` без параметров.
Пример использования метода `enqueue()` можно найти в функции `WmParallelSolver::advance()`:
```c++
executor.enqueue([this, idx]() {
        this->grid_.access_node(idx)->execute();
        semaphores_[idx].release();
    });
```
Тут же стоит заметить, что использование инструментов STL вроде `std::function` оправдано лишь в случае высоких временных затрат у исполняемых Executor'ом операций, что очевидно верно при параллельных вычислениях на уровне потоков ОС.

## реализация
Простейший Executor, выполняющий все вычисления последовательно в одном потоке, 
может быть реализован очень просто (см. sequential_executor.h):
```c++
class WmSequentialExecutor final : public WmAbstractExecutor
{
public:
    WmSequentialExecutor() = default;
    void enqueue(std::function<void()> func) override final
    {
        std::move(func)();
    }
};
```
Самый простой многопоточный Executor - ThreadPool сохраняет все задания в общей очереди и выполняет их в порядке 
First in - First out на нескольких потоках (см. thread_pool_executor.h).
```c++
class WmThreadPoolExecutor final : public WmAbstractExecutor
{
public:
...
    void enqueue(std::function<void()> func) override final
    {
        std::unique_lock<std::mutex> lock(mutex_); // lock mutex to guard queue
        tasks_.push(std::move(func)); // add task to queue

        lock.unlock(); // unlock before notification
        cond_var_.notify_one(); // notify one thread about new task
    }
...
};
```

В задаче волнового моделирования Executor почти всегда выполняет метод `execute()` некоторой вершины графа разбиения.
Учитывая это, в дальнейшем можно ограничить интерфейс Executor'а применительно к данной задаче, 
чтобы упростить его реализацию средствами OpenMP и MPI.