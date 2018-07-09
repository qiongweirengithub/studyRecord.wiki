# Suppliers

    1. com.google.common.base.Suppliers
         (1). Supplier<T> memoize(Supplier<T> delegate)
         (2). Supplier<T> memoizeWithExpiration(Supplier<T> delegate)
         (3). Supplier<T> synchronizedSupplier(Supplier<T> delegate)

    2. MemoizingSupplier<T>   ->  Supplier<T> 的单例实现
         (1)  T get();

    3. ExpiringMemoizingSupplier<T>    ->   Supplier<T> 的单例实现

   
    4. ThreadSafeSupplier<T>           ->  Supplier<T> 的单例实现 

## Suppliers 使用示例
[使用示例](https://segmentfault.com/a/1190000004541657)
