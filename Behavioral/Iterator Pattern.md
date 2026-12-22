# Iterator Pattern

## Intent

Provide a way to access the elements of an aggregate object sequentially without exposing its underlying representation.

## Problem

A collection may store its elements in different ways: an array, a linked list, a tree, or a hash table. If clients traverse the collection directly, they become coupled to its internal representation. Adding a new traversal algorithm or a new collection type requires duplicating traversal logic.

The Iterator pattern extracts traversal into a separate iterator object that knows how to move through the collection while keeping its representation hidden.

## When to Use

- When you want to traverse a collection without exposing its internal structure.
- When you need multiple simultaneous traversals of the same collection.
- When you want a uniform interface for traversing different collection types.
- When you want to change the collection's representation without changing client code.

## When Not to Use

- When the collection is a simple array or list and direct iteration is already clear and safe.
- When a simple language-level `for-each` loop is sufficient and you do not need custom traversal behavior.

## Pros

1. It follows the **Single Responsibility Principle**: traversal logic is separated from collection logic.
2. It follows the **Open/Closed Principle**: new collection and iterator types can be introduced without changing client code.
3. It hides the collection's internal representation.
4. Multiple iterators can traverse the same collection independently.

## Cons

1. The pattern can be overkill for simple collections.
2. A custom iterator adds extra classes and indirection.
3. Concurrent modification can cause `ConcurrentModificationException` or invalid traversal if the collection changes while iterating.
4. Specialized iterators (for example, filtered or reversed) add more classes.

## Structure

```mermaid
classDiagram
    class Iterator {
        <<interface>>
        +hasNext() boolean
        +next() String
    }
    class IterableCollection {
        <<interface>>
        +createIterator() Iterator
    }
    class Playlist {
        -List songs
        +addSong(String song) void
        +createIterator() Iterator
    }
    class PlaylistIterator {
        -List songs
        -int index
        +hasNext() boolean
        +next() String
    }
    Iterator <|.. PlaylistIterator
    IterableCollection <|.. Playlist
    Playlist ..> PlaylistIterator : creates
    PlaylistIterator --> Playlist : traverses
```

```mermaid
sequenceDiagram
    participant Client
    participant Playlist
    participant PlaylistIterator
    Client->>Playlist: createIterator()
    Playlist-->>Client: PlaylistIterator
    loop while hasNext() is true
        Client->>PlaylistIterator: hasNext()
        PlaylistIterator-->>Client: true
        Client->>PlaylistIterator: next()
        PlaylistIterator-->>Client: song
    end
```

## Design Considerations

1. Define an `Iterator` interface with methods to check for a next element and return the next element.
2. Define an `IterableCollection` interface that creates an iterator.
3. Implement the concrete collection and its iterator.
4. Decide whether the iterator should support removal; if yes, define how removal interacts with the traversal.
5. Fail fast when the collection is modified during iteration, or define clear behavior for concurrent modification.
6. Keep the iterator state separate from the collection state so multiple iterators can coexist.

## Code Example (Java)

### Iterator and Collection Interfaces

```java
public interface Iterator<T> {
    boolean hasNext();
    T next();
}

public interface IterableCollection<T> {
    Iterator<T> createIterator();
}
```

### Concrete Collection

```java
import java.util.ArrayList;
import java.util.List;

public class Playlist implements IterableCollection<String> {
    private final List<String> songs = new ArrayList<>();

    public void addSong(String song) {
        songs.add(song);
    }

    @Override
    public Iterator<String> createIterator() {
        return new PlaylistIterator(songs);
    }

    public static class PlaylistIterator implements Iterator<String> {
        private final List<String> songs;
        private int index;

        public PlaylistIterator(List<String> songs) {
            this.songs = songs;
        }

        @Override
        public boolean hasNext() {
            return index < songs.size();
        }

        @Override
        public String next() {
            if (!hasNext()) {
                throw new IllegalStateException("No more songs");
            }
            return songs.get(index++);
        }
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        Playlist playlist = new Playlist();
        playlist.addSong("Song A");
        playlist.addSong("Song B");
        playlist.addSong("Song C");

        Iterator<String> iterator = playlist.createIterator();
        while (iterator.hasNext()) {
            System.out.println(iterator.next());
        }
    }
}
```

```mermaid
classDiagram
    class Iterator {
        <<interface>>
        +hasNext() boolean
        +next() String
    }
    class IterableCollection {
        <<interface>>
        +createIterator() Iterator
    }
    class Playlist {
        -List songs
        +addSong(String song) void
        +createIterator() Iterator
    }
    class PlaylistIterator {
        -List songs
        -int index
        +hasNext() boolean
        +next() String
    }
    Iterator <|.. PlaylistIterator
    IterableCollection <|.. Playlist
    Playlist ..> PlaylistIterator : creates
    PlaylistIterator --> Playlist : reads songs
```

## Related Patterns

- **Composite** often uses Iterator to traverse tree structures.
- **Factory Method** can be used to create iterators without specifying their concrete class.
- **Memento** can capture the iterator's state for later restoration.
- **Visitor** can perform operations across a collection, while Iterator focuses on sequential access.
