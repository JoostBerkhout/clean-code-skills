# Resource Management (CPP4, CPP5)

Every resource (memory, files, locks, sockets) is owned by exactly one object whose destructor releases it. That is RAII. It makes leaks and double frees structurally impossible, and it is what makes exceptions safe.

## Ownership Ladder (use the first that fits)

1. **Value on the stack / member by value**: `Server server(sim, config);`
2. **Standard container**: `std::vector<Customer>`, `std::string`, `std::array`
3. **`std::unique_ptr<T>`**: single owner, needed for polymorphism, optional presence, or a stable address
4. **`std::shared_ptr<T>`**: only when ownership is *genuinely* shared and no single object can outlive the others. Example: an event held by the scheduler's queue *and* by its creator so it can be cancelled later

```cpp
// Bad - owning raw pointer: who deletes it? What if Run() throws?
Customer* customer = new Customer(sim.Now());
queue_.push(customer);
...
delete queue_.front();

// Good - the container owns the value
std::queue<Customer> queue_;
queue_.push(Customer{sim.Now()});

// Good - polymorphic objects owned by a container
std::vector<std::unique_ptr<Machine>> machines_;
machines_.push_back(std::make_unique<Lathe>(config));
```

- Create smart pointers with `std::make_unique` / `std::make_shared`, never `std::unique_ptr<T>(new T)`.
- `shared_ptr` is not a default. It hides who owns what, costs an atomic refcount, and allows cycles. If you reach for it, name the second owner.

## Non-Owning Access

Raw pointers and references are fine as observers, never as owners:

| Need | Use |
|------|-----|
| Required object, not reseated | `T&` / `const T&` |
| Optional object, or must be reseated | `T*` / `const T*` (non-owning) |
| Read-only string | `std::string_view` |
| Contiguous elements | `std::span<T>` / `std::span<const T>` |

```cpp
// Good - Ambulance observes a hospital it does not own
class Ambulance {
 private:
  const Hospital* destination_ = nullptr;  ///< Not owned; null while idle
};
```

Don't pass a smart pointer to a function that only uses the object. Pass `T&`. Take `std::unique_ptr<T>` by value only to transfer ownership, and `std::shared_ptr<T>` by value only to share it.

## Lifetime Traps

A view must not outlive what it views:

```cpp
// Bad - dangling: the temporary string dies at the end of the statement
std::string_view name = customer.Name() + " (VIP)";

// Bad - dangling: the vector may reallocate
const Customer& first = customers.front();
customers.push_back(next);   // first may now dangle

// Good - own the result when it is computed
const std::string name = customer.Name() + " (VIP)";
```

- Never store a `std::string_view`/`std::span` member unless the class documents who keeps the data alive.
- Reference members (`desvu::Simulator& sim_;`) are acceptable for long-lived collaborators that outlive the object. They make the class non-assignable, and that's often what you want.

## Rule of Zero (default)

If every member manages itself (values, containers, smart pointers), declare **no** destructor, copy, or move operations. The compiler generates correct ones.

```cpp
// Good - Rule of Zero: nothing to write
class SolutionStorage {
 private:
  std::vector<Solution> solutions_;
  std::unordered_map<int, double> mean_profit_by_order_size_;
};
```

## Rule of Five (only for raw-resource wrappers)

If a class directly owns a raw resource (C handle, file descriptor), give it all five special members or delete the copy operations. Keep such a class tiny and do nothing but wrap the resource:

```cpp
class CsvFile {
 private:
  std::FILE* file_;

 public:
  explicit CsvFile(const char* path) : file_(std::fopen(path, "w")) {
    if (file_ == nullptr) throw std::runtime_error("cannot open CSV file");
  }
  ~CsvFile() {
    if (file_ != nullptr) std::fclose(file_);  // null after a move
  }

  CsvFile(const CsvFile&) = delete;
  CsvFile& operator=(const CsvFile&) = delete;
  CsvFile(CsvFile&& other) noexcept
      : file_(std::exchange(other.file_, nullptr)) {}
  CsvFile& operator=(CsvFile&& other) noexcept {
    std::swap(file_, other.file_);
    return *this;
  }
};
```

Getting all five right is subtle (note the moved-from null check). Usually you can avoid it: `std::ofstream`, or a `std::unique_ptr` with a custom deleter, gives you Rule of Zero again.

## Polymorphic Base Classes

A class meant to be deleted through a base pointer needs a `virtual` destructor (or a `protected` non-virtual one):

```cpp
class Event {
 public:
  virtual ~Event() = default;
  virtual void Action(Simulator& sim) = 0;
};
```

A polymorphic base should also suppress copying, so that `Event copy = arrival;` can't silently slice off the derived part (Core Guidelines C.67). Add `Event(const Event&) = delete;` and `Event& operator=(const Event&) = delete;`. clang-tidy's `cppcoreguidelines-special-member-functions` flags bases that forget this.
