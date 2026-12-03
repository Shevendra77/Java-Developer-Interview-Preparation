# HashMap in Java

## 1. Introduction

`HashMap` is a class in the Java Collections Framework that stores data in **key-value pairs**.

### Key Characteristics

- Implements the `Map` interface.
- Does not allow duplicate keys.
- Allows duplicate values.
- Allows one null key and multiple null values.
- Does not maintain insertion order.
- Not thread-safe.

## 2. Internal Working

HashMap internally uses a **Hash Table (Bucket Array)** to store key-value pairs.

### Internal Components

- **Hashing:** Converts a key into a hash value.
- **Bucket Array:** Stores entries at calculated indexes.
- **Linked List:** Handles collisions.
- **Red-Black Tree:** Handles heavily populated buckets under applicable conditions.
- **Node:** Stores hash, key, value, and next reference.

### Working Steps

1. **Hashing:** Calls the key's `hashCode()` method.
2. **Hash Spreading:** Spreads hash bits to improve distribution.
3. **Index Calculation:** Calculates the bucket index.
4. **Collision Checking:** Checks whether the bucket already contains an entry.
5. **Key Comparison:** Uses `equals()` to identify an existing key.
6. **Insertion / Update:** Creates a new node or updates the existing value.

### Diagram 1: HashMap put() Internal Workflow

```mermaid
flowchart TD
    A["map.put(101, Rahul)"] --> B["hashCode()"]
    B --> C["Hash Spreading"]
    C --> D["Calculate Bucket Index"]
    D --> E{"Bucket Empty?"}
    E -->|Yes| F["Create New Node"]
    E -->|No| G["Compare Keys using equals()"]
    G --> H{"Same Key?"}
    H -->|Yes| I["Update Existing Value"]
    H -->|No| J["Handle Collision"]
    J --> F
    F --> K["Store Entry"]
    I --> K
```

### Diagram 2: HashMap Internal Structure

```mermaid
flowchart TD
    A["HashMap"] --> B["Bucket Array"]
    B --> C["Bucket 0"]
    B --> D["Bucket 1"]
    B --> E["Bucket 2"]
    B --> F["Bucket 3"]

    C --> G["Node: 101, Rahul"]
    D --> H["Node: 102, Aman"]
    E --> I["Node: 103, Priya"]
    F --> J["Empty"]
```

*Note: These are conceptual diagrams. Actual bucket positions depend on hash calculations.*

## 3. Syntax

```java
HashMap<Integer, String> map = new HashMap<>();
```

Using the Map interface:

```java
Map<Integer, String> map = new HashMap<>();
```

## 4. Java Example

```java
import java.util.HashMap;
import java.util.Map;

public class Main {

    public static void main(String[] args) {

        Map<Integer, String> students = new HashMap<>();

        // Insert elements
        students.put(101, "Rahul");
        students.put(102, "Aman");
        students.put(103, "Priya");

        // Retrieve value
        System.out.println(students.get(101));

        // Remove element
        students.remove(102);

        // Check key
        System.out.println(students.containsKey(103));

        // Iterate HashMap
        students.forEach((key, value) ->
            System.out.println(key + " : " + value)
        );
    }
}
```

### Output

```text
Rahul
true
101 : Rahul
103 : Priya
```

## 5. Important Methods

| Method | Description |
|---|---|
| `put()` | Inserts or updates an entry |
| `get()` | Retrieves a value |
| `remove()` | Removes an entry |
| `containsKey()` | Checks key existence |
| `containsValue()` | Checks value existence |
| `keySet()` | Returns all keys |
| `values()` | Returns all values |
| `entrySet()` | Returns all entries |
| `getOrDefault()` | Returns a default value if key is absent |
| `putIfAbsent()` | Inserts only if key is absent |

## 6. Time Complexity

| Operation | Average | Worst Case |
|---|---|---|
| `put()` | O(1) | O(n) |
| `get()` | O(1) | O(n) |
| `remove()` | O(1) | O(n) |
| `containsKey()` | O(1) | O(n) |

*Note: Tree bins can provide O(log n) operations under applicable conditions.*

## 7. Important Concepts

| Concept | Description |
|---|---|
| Default Capacity | 16 |
| Load Factor | 0.75 |
| Collision | Multiple keys map to the same bucket |
| `hashCode()` | Generates an integer hash code |
| `equals()` | Checks logical equality |
| Resizing | Expands the bucket array when threshold is exceeded |

### Diagram 3: Collision Handling

```mermaid
flowchart TD
    A["Bucket Index: 3"] --> B["Existing Node"]
    B --> C["New Key Maps to Same Bucket"]
    C --> D{"Key Already Exists?"}
    D -->|Yes| E["Update Value"]
    D -->|No| F["Add Node to Linked List"]
    F --> G["Treeify if Conditions Are Met"]
```

## 8. Real-World Example

**Student ID → Student Name**

```java
HashMap<Integer, String> students = new HashMap<>();

students.put(101, "Rahul");
students.put(102, "Aman");
students.put(103, "Priya");

System.out.println(students.get(101));
```

Output:

```text
Rahul
```

## 9. Common Interview Questions

1. What is HashMap in Java?
2. How does HashMap work internally?
3. How does HashMap handle collisions?
4. What is the difference between `hashCode()` and `equals()`?
5. What is the default capacity and load factor?
6. What happens when duplicate keys are inserted?
7. What happens when two keys have the same hash code?
8. HashMap vs Hashtable vs ConcurrentHashMap?

## 10. Quick Revision

- HashMap stores key-value pairs.
- Implements the `Map` interface.
- Does not allow duplicate keys.
- Allows one null key and multiple null values.
- Uses hashing and bucket arrays.
- Handles collisions using linked lists or tree bins.
- Default capacity: 16.
- Default load factor: 0.75.
- Average operation complexity: O(1).
- Not thread-safe.
