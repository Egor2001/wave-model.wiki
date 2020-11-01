# Solvers
## описание
Solver - объект, решающий задачу моделирования на конкретной сетке с помощью конкретного тайлинга, метода хранения данных, шаблона вычислений и размера сетки.
Solver реализуется как шаблонный класс, принимающий типы тайлинга (`TTiling`), слоя (`TLayer`) и шаблона (`TStenciil`), и ранги сторон сетки вычислений (`NRankX` и `NRankY`, так что размер сетки равен `1 << NRankX` X `1 << NRankY`).
```c++
template<typename TStencil, typename TTiling, 
         template<typename, size_t, size_t> typename TLayer, 
         size_t NRankX, size_t NRankY>
class WmGeneralSolver2D
...
```
В случае параллельных вычислений добавляется класс сетки (`TGrid`), который, в свою очередь, содержит в себе все необходимые типы и размеры.
Поэтому прототип параллельного solver'а выглядит чуть проще:
```c++
template<typename TGrid>
class WmParallelSolver2D
{
public:
    using TStencil = typename TGrid::TStencil;
    using TTiling = typename TGrid::TTiling;
    using TLayer = typename TGrid::TLayer;

    static constexpr size_t NCellRank = TGrid::NCellRank;
    static constexpr size_t NRankX = TLayer::NRankX;
    static constexpr size_t NRankY = TLayer::NRankY;
...
```
## реализация
Поскольку дальше важен только параллельный случай, рассматриваем `WmParallelSolver2D`. 

За создание solver'а отвечает конструктор
```c++
template<typename TInitFunc>
WmParallelSolver2D(double length, double dtime, TInitFunc&& init_func)
```
где `length` и `dtime` - параметры шаблона вычислений (`stencil`), 
а `init_func` - функция инициализации нулевого слоя, отвечающего за начальные условия.

Основные методы solver'а - `advance()` и `layer()`:
```c++
void advance(WmAbstractExecutor& executor, size_t count);
const TLayer& layer() const noexcept;
```
Метод `advance()` позволяет пересчитать `count` слоев сетки, метод `layer()` - получить верхний посчитанный слой.
Параметр `executor` отвечает за выполнение и синхронизацию вычислений (см. страницу Executors, `sequential_executor.h`, `thread_pool_executor.h`).