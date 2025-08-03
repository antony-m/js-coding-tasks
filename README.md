# JS Coding Tasks

<hr />
Create polyfill for array map

```javascript
[1, 2, 3].myMap((item, index) => item + index);
```

Solution:
```javascript
Array.prototype.myMap = function (callback) {
  const arr = this;
  const newArr = [];
  for (let i = 0; i < arr.length; i++) {
    newArr.push(callback(arr[i], i, this));
  }
  return newArr;
};

console.log([1, 2, 3].myMap((item, index) => item + index)) // 1, 3, 5
```
<hr />

Create debounce function
```javascript
const debounced = debounce(() => console.log('debounce'), 500);
```

Solution:
```javascript
function debounce(fn, delay) {
  let timeout;
  return function (...args) {
    const context = this;
    clearTimeout(timeout);
    timeout = setTimeout(() => {
      fn.apply(context, args);
    }, delay);
  };
}

const debounced = debounce(() => console.log('debounce'), 500);
debounced();
debounced();
```
<hr />

Create throttle function
```javascript
const throttled = throttle(() => console.log('throttle'), 500);
```

Solution:
```javascript
function throttle(fn, time) {
  let lastExecution = 0;
  return function (...args) {
    if (+new Date() - lastExecution > time) {
      fn.apply(this, args);
      lastExecution = +new Date();
    }
  };
}

const throttled = throttle(() => console.log('throttle'), 500);
throttled();
throttled();
```

<hr />

Create shuffle function
```javascript
shuffle([1,2,3,4,5,6,7,8,9]) // random order => [6,2,4,7,9,1,3,5,8]
````

Solution:
```javascript
function shuffle(arr) {
  for (let i = 0; i < arr.length; i++) {
    const randIndex = Math.floor(Math.random() * i);
    [arr[i], arr[randIndex]] = [arr[randIndex], arr[i]];
  }

  return arr;
}

console.log(shuffle(arr))
```

<hr />

Create memo function

```javascript
console.log(memoized(4)); // executing...
console.log(memoized(4)); // returning cached value
```

Solution:

```javascript
const pow = (a) => {
  console.log('executing...');
  return a * a;
};

const memo = (fn) => {
  const cache = {};
  return function (num) {
    if (cache[num]) {
      return cache[num];
    }
    const result = fn(num);
    cache[num] = result;
    return result;
  };
};

const memoized = memo(pow);
console.log(memoized(4)); // executing... 16
console.log(memoized(4)); // 16
```
<hr />

Create pipe function

```javascript
const times = (y) => (x) => x * y;
const calculationOne = pipe([times(2), times(3)]);
calculationOne(2); //12
```

Solution:
```javascript
const times = (y) => (x) => x * y;

const pipe = (arr) => {
  return function (num) {
    return arr.reduce((acc, curr) => {
      return curr(acc);
    }, num);
  };
};

const calculationOne = pipe([times(2), times(3)]);

console.log(calculationOne(2)); //12
```
<hr />

Create a function to get all possible substrings of a given string
```javascript
getSubstrings('abcd');
// 'a', 'ab', 'abc', 'abcd', 'b', 'bc', 'bcd', 'c', 'cd', 'd'
```

Solution:
```javascript
function getSubstrings(str) {
  const result = [];
  for (let i = 0; i < str.length; i++) {
    for (let j = i + 1; j <= str.length; j++) {
      result.push(str.slice(i, j));
    }
  }
  return result;
}

console.log(getSubstrings('abcd')); 
// ['a', 'ab', 'abc', 'abcd', 'b', 'bc', 'bcd', 'c', 'cd', 'd']
```
<hr />

Create a function to get all subsets of given array elements

```javascript
getSubsets([1, 2, 3]); // [[],[1],[2],[1,2],[3],[1,3],[2,3],[1,2,3]];
```

Solution:
```javascript
function getSubsets(input) {
  const queue = [[]];
  for (const num of input) {
    const size = queue.length;
    for (let i = 0; i < size; i++) {
      queue.push([...queue[i], num]);
    }
  }
  console.log(queue);
}
console.log(getSubsets([1,2,3]));
// [[],[1],[2],[1,2],[3],[1,3],[2,3],[1,2,3]];
```
<hr />

Find sum of all values:

```javascript
const tree = [
  {
    value: 5,
    children: [
      { value: 10, children: [{ value: 2 }] },
      { value: 3, children: [{ value: 4 }, { value: 8, children: [{ value: 9 }] }] },
    ],
  },
];
```
Solution 1:
```javascript
function recursive(tree) {
  let sum = 0;
  for (const node of tree) {
    sum += node.value;
    if (!node.children) {
      continue;
    }
    sum += recursive(node.children);
  }
  return sum;
}
```
Solution 2:
```javascript
function iterative(tree) {
  if (!tree.length) {
    return 0;
  }
  let sum = 0;
  let queue = [];
  tree.forEach(node => queue.unshift(node));

  while (queue.length > 0) {
    const node = queue.shift();
    sum += node.value;
    if (node.children) {
      node.children.forEach(node => queue.unshift(node));
    }
  }

  return sum;
}

console.log(recursive(tree)); // 41
console.log(iterative(tree)); // 41
```
<hr />

Merge Sorted Arrays:

```javascript
const arr1 = [1, 3, 5, 7];
const arr2 = [2, 4];
```
Solution:
```javascript
function mergeSortedArrays(arr1, arr2) {
  const merged = [];
  let i = 0,
    j = 0;

  while (i < arr1.length && j < arr2.length) {
    if (arr1[i] < arr2[j]) {
      merged.push(arr1[i++]);
    } else {
      merged.push(arr2[j++]);
    }
  }
  return [...merged, ...arr1.slice(i), ...arr2.slice(j)];
}

console.log(mergeSortedArrays([1, 3, 5, 7], [2, 4])); // [1,2,3,4,5,6,7]
```
<hr />

Find Ranges:

```javascript
const list = [-6, -3, -2, -1, 0, 1, 3, 4, 5, 7, 8, 9, 10, 11, 14, 15, 17, 18, 19, 20];
// -6,-3-1,3-5,7-11,14,15,17-20
```

Solution:
```javascript
function getRanges(list) {
  let result = String(list[0]);
  let rangeLength = 0;
  for (let i = 0; i < list.length; i++) {
    if (list[i + 1] - list[i] === 1) {
      rangeLength++;
      continue;
    }

    if (rangeLength > 0) {
      result += `${rangeLength === 1 ? ',' : '-'}${list[i]}`;
      rangeLength = 0;
    }

    if (i !== list.length - 1) {
      result += `,${list[i + 1]}`;
    }
  }

  return result;
}

console.log(getRanges([-6, -3, -2, -1, 0, 1, 3, 4, 5, 7, 8, 9, 10, 11, 14, 15, 17, 18, 19, 20]));
// -6,-3-1,3-5,7-11,14,15,17-20
```
<hr />

Format currency:

```javacript
-1234894.56 -> -$1,234,894.56
```

Solution:

```javascript
function formatCurrency(amount, symbol = '$') {
  const [dollars, cents] = String(amount).split('.');
  const chunks = [];
  let result = amount < 0 ? `-${symbol}` : symbol;
  let currAmount = Math.abs(amount);

  while (currAmount > 0) {
    chunks.push(Math.floor(currAmount % 1000));
    currAmount = Math.floor(currAmount / 1000);
  }
  result = `${result}${chunks.reverse().join(',')}.${cents}`;
  return result;
}

console.log(formatCurrency(-1234894.56)); // -$1,234,894.56
```

<hr />

Find arrays intersection:

```javascript
function findIntersection(arrays) {
  const result = [];
  if (!arrays.length) {
    return result;
  }
  const [firstArr, ...otherArrays] = arrays;
  const otherSets = otherArrays.map((array) => new Set(array));
  for (const firstArrElem of firstArr) {
    if (otherSets.every((otherSet) => otherSet.has(firstArrElem))) {
      result.push(firstArrElem);
    }
  }
  return result;
}

console.log(findIntersection([[1,2,3], [2,3,4], [2,3,5]])) //[2, 3]
console.log(findIntersection([[1,2,3], [4,5,6]])) //[]
```
<hr />

Check if 2 persons have common ancestor in a graph:


        14  13
         |   |
    1   2    4   12
     \ /   / | \ /
      3   5  8  9
       \ / \     \
       6   7     11

```javascript
const parentChildPairs = [
  [1, 3],
  [2, 3],
  [3, 6],
  [5, 6],
  [5, 7],
  [4, 5],
  [4, 8],
  [4, 9],
  [9, 11],
  [14, 4],
  [13, 12],
  [12, 9],
];

// hasCommonAncestor(parentChildPairs, 5, 8)); // => true
```

Solution:
```javascript
function hasCommonAncestor(parentChildPairs, person1, person2) {
  function buildGraph(parentChildPairs) {
    const graph = parentChildPairs.reduce((acc, curr) => {
      const [parent, child] = curr;
      if (acc[child]) {
        acc[child].push(parent);
      } else {
        acc[child] = [parent];
      }
      return acc;
    }, {});
    return graph;
  }

  function getAncestorsDfs(graph, root, ancestors = new Set()) {
    if (root in graph) {
      for (let parent of graph[root]) {
        if (!ancestors.has(parent)) {
          ancestors.add(parent);
          getAncestorsDfs(graph, parent, ancestors);
        }
      }
    }
    return ancestors;
  }

  // alternative method
  // function getAncestorsBfs(graph, root) {
  //   const queue = [root];
  //   const ancestors = new Set();
  //
  //   while (queue.length > 0) {
  //     let node = queue.shift();
  //     if (node !== root) {
  //       ancestors.add(node);
  //     }
  //     if (graph[node]) {
  //       queue.push(...graph[node]);
  //     }
  //   }
  //   return ancestors;
  // }

  const graph = buildGraph(parentChildPairs);
  const ancestors1 = getAncestorsDfs(graph, person1);
  const ancestors2 = getAncestorsDfs(graph, person2);
  
  return [...ancestors1].some((ancestor1) => ancestors2.has(ancestor1));
}

console.log(hasCommonAncestor(parentChildPairs1, 3, 8)); // => false
console.log(hasCommonAncestor(parentChildPairs1, 5, 8)); // => true
```
<hr />

Group anagrams:

```javascript
const anagrams = [
  'cat',
  'listen',
  'god',
  'dog',
  'art',
  'enlist',
  'act',
  'tac',
  'silent',
  'rat',
  'abc',
  'cab',
  'tar',
  'bac',
];

/*
  ["cat", "act", "tac"],
  ["listen", "enlist", "silent"],
  ["god", "dog"],
  ["art", "rat", "tar"],
  ["abc", "cab", "bac"],
*/

```

Solution:

```javascript
function groupAnagrams(anagrams) {
  const map = {};

  anagrams.forEach((anagram) => {
    const sorted = anagram.split('').sort().join('');
    map[sorted] = map[sorted] || [];
    map[sorted].push(anagram);
  });

  return Object.values(map);
}

console.log(groupAnagrams(anagrams)); // [["cat","act","tac"], ["listen","enlist","silent"], ["god","dog"], ["art","rat","tar"], ["abc","cab","bac"]]
```
<hr />

Write event emitter class with subscribe, emit, release methods

```javascript
function callback1(x, y) {
  console.log(x + y, 'event1');
}

function callback2(x, y) {
  console.log(x + y, 'event2');
}

const emitter = new EventEmitter();
const sub1 = emitter.subscribe('event1', callback1);
const sub2 = emitter.subscribe('event2', callback2);

emitter.emit('event1', 1, 2); // 3 'event1'
emitter.emit('event2', 3, 4); // 7 'event2'

sub1.release();
sub2.release();

emitter.emit('event1', 1, 2); // empty
emitter.emit('event2', 3, 4); // empty
```

Solution:
```javascript
class EventEmitter {
  constructor() {
    this.events = {};
  }

  subscribe(event, cb) {
    this.events[event] = this.events[event] ? [...this.events[event], cb] : [cb];
    return {
      release: () => {
        this.events[event].pop();
      },
    };
  }

  emit(event, ...args) {
    if (this.events[event]) {
      this.events[event].forEach((cb) => {
        cb(...args);
      });
    }
    return this;
  }
}

function callback1(x, y) {
  console.log(x + y, 'event1');
}

function callback2(x, y) {
  console.log(x + y, 'event2');
}

const emitter = new EventEmitter();
const sub1 = emitter.subscribe('event1', callback1);
const sub2 = emitter.subscribe('event2', callback2);

emitter.emit('event1', 1, 2); // 3 'event1'
emitter.emit('event2', 3, 4); // 7 'event2'

sub1.release();
sub2.release();

emitter.emit('event1', 1, 2); // empty
emitter.emit('event2', 3, 4); // empty
```

<hr />

Create function retry

```javascript
const fakeApi = async () => {
  return new Promise((resolve, reject) => {
    setTimeout(() => reject({ success: false }), 300);
  });
};

retry(3, 200).then(res => console.log(res)).catch(e => console.log(e)); // attempt 1, attempt 2, attempt 3 {success: false}
```

Solution:

```javascript
async function retry(attempts, delay) {
  for (let i = 1; i <= attempts; i++) {
    try {
      console.log('attempt ', i);
      return await fakeApi();
    } catch (e) {
      await new Promise((res) => setTimeout(() => res(), delay));
      if (i === attempts) {
        return e;
      }
    }
  }
}

retry(3, 200).then(res => console.log(res)).catch(e => console.log(e)); // attempt 1, attempt 2, attempt 3 {success: false}
```
<hr />

Implement MyPick typescript utility type

```typescript
interface Todo {
  title: string;
  description: string;
  completed: boolean;
}

type TodoPreview = MyPick<Todo, 'title' | 'completed'>;

const todo: TodoPreview = {
  title: 'clean room',
  completed: false,
};
```

Solution:

```typescript
type MyPick<T, Keys extends keyof T> = { [K in Keys]: T[K] };
```

<hr />

Map users with results to have totalScore and latestDate

```javascript
const users = [
  { id: 1, name: 'John', age: 24 },
  { id: 2, name: 'Kate', age: 35 },
  { id: 3, name: 'Serge', age: 42 },
];

const results = [
  { userId: 1, score: 40, date: '2025-01-13T17:01:25.373Z' },
  { userId: 1, score: 90, date: '2024-05-15T17:01:25.373Z' },
  { userId: 2, score: 50, date: '2023-02-15T17:01:25.373Z' },
  { userId: 2, score: 10, date: '2024-09-15T17:01:25.373Z' },
  { userId: 3, score: 10, date: '2023-02-15T17:01:25.373Z' },
  { userId: 3, score: 30, date: '2025-03-05T17:01:25.373Z' },
];

getLatestResults(users, results);
/*
[
  { userId: 1, totalScore: 130, latestDate: '2025-01-13T17:01:25.373Z', name: 'John', age: 24 },
  { userId: 2, totalScore: 60, latestDate: '2024-09-15T17:01:25.373Z', name: 'Kate', age: 35 },
  { userId: 3, totalScore: 40, latestDate: '2025-03-05T17:01:25.373Z', name: 'Serge', age: 42 },
];
 */
```

Solution:

```javascript
function getLatestResults(users, results) {
  const mappedResults = results.reduce((acc, curr) => {
    const { userId, score, date } = curr;
    if (acc[userId]) {
      acc[userId].totalScore += score;
      acc[userId].latestDate = new Date(acc[userId].latestDate) < new Date(date) ? date : acc[userId].latestDate;
    } else {
      acc[userId] = { userId, totalScore: score, latestDate: date };
    }
    return acc;
  }, {});
  const usersMap = new Map();
  users.forEach((user) => usersMap.set(user.id, { name: user.name, age: user.age }));
  return Object.values(mappedResults).map((result) => {
    const mappedObj = usersMap.get(result.userId);
    return { ...result, ...mappedObj };
  });
}

console.log(getLatestResults(users, results));
/*
[
  { userId: 1, totalScore: 130, latestDate: '2025-01-13T17:01:25.373Z', name: 'John', age: 24 },
  { userId: 2, totalScore: 60, latestDate: '2024-09-15T17:01:25.373Z', name: 'Kate', age: 35 },
  { userId: 3, totalScore: 40, latestDate: '2025-03-05T17:01:25.373Z', name: 'Serge', age: 42 },
];
 */
```

