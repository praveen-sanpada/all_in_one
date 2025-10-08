# JavaScript Interview Q&A (120) — Copy‑Paste Friendly

> Format: `Q# Question` then `Answer` with concise explanation and code where helpful.

---

## Core Language

Q1. What are the primitive types in JavaScript?
Answer:
- `string`, `number`, `bigint`, `boolean`, `symbol`, `undefined`, `null`.
- Everything else is an object.

---

Q2. Explain `==` vs `===`.
Answer:
- `===` checks value **and** type (no coercion).
- `==` allows coercion (use sparingly).
```js
0 == false // true
0 === false // false
```

---

Q3. What is hoisting?
Answer:
- Declarations are moved to the top of scope at compile time.
- `var` hoisted & initialized to `undefined`; `let/const` hoisted but in TDZ.
```js
console.log(a); // undefined
var a = 1;

console.log(b); // ReferenceError (TDZ)
let b = 2;
```

---

Q4. What is the Temporal Dead Zone (TDZ)?
Answer:
- Period between entering scope and the actual `let/const` initialization where access throws.

---

Q5. Difference between `var`, `let`, and `const`?
Answer:
- `var`: function-scoped, redeclarable.
- `let`: block-scoped, re-assignable.
- `const`: block-scoped, cannot rebind (but object props can change).

---

Q6. How does `this` work in JavaScript?
Answer:
- Determined by call-site: default/global, implicit (obj.method()), explicit (call/apply/bind), constructor (`new`), and lexical for arrows.
```js
const obj = { x: 1, f(){ return this.x; } };
obj.f(); // 1
const g = obj.f;
g(); // undefined (strict)
```

---

Q7. Arrow function `this` vs regular function?
Answer:
- Arrow functions capture lexical `this`; regular functions bind at call-site.
```js
const obj = { x: 1, f: () => this.x };
obj.f(); // undefined
```

---

Q8. What are closures?
Answer:
- A function that remembers its lexical environment.
```js
function makeCounter(){
  let c = 0;
  return () => ++c;
}
```

---

Q9. How do prototypes work?
Answer:
- Objects delegate to `[[Prototype]]` chain for property lookup.
```js
const a = {a:1};
const b = Object.create(a);
b.a; // 1
```

---

Q10. Difference between prototype and `__proto__`?
Answer:
- `prototype` is a property on constructor functions used when creating new instances.
- `__proto__` (or `Object.getPrototypeOf(obj)`) is the actual prototype of the instance.

---

Q11. What is the difference between `Object.freeze` and `const`?
Answer:
- `const` prevents rebinding; `Object.freeze(obj)` makes object properties immutable (shallow).

---

Q12. How to deep clone safely for structured data?
Answer:
- `structuredClone(obj)` or `JSON.parse(JSON.stringify(obj))` (loses functions/undefined).
```js
const copy = structuredClone(original);
```

---

Q13. How do you check if a value is array?
Answer:
```js
Array.isArray(x);
```

---

Q14. How to create a true copy of an array/object?
Answer:
```js
const a2 = [...a];
const o2 = {...o};
```

---

Q15. Why prefer `Map`/`Set` over Object/Array in some cases?
Answer:
- Arbitrary keys, predictable iteration order, better performance for frequent add/remove/lookups.

---

Q16. Explain destructuring with defaults.
Answer:
```js
const {a=1,b=2} = {};
const [x=10,y=20] = [5];
```

---

Q17. What are rest and spread operators?
Answer:
- Rest collects remaining args: `function f(...xs){}`.
- Spread expands: `[...arr]`, `{...obj}`.

---

Q18. What is optional chaining and nullish coalescing?
Answer:
```js
user?.address?.city
value ?? defaultValue // only if null/undefined
```

---

Q19. What are tagged template literals?
Answer:
- Functions that process template literals.
```js
function tag(strings, ...values){ return strings[0] + values.join('|'); }
tag`Hi ${'A'} ${'B'}`; // "Hi A|B"
```

---

Q20. Explain iterables and iterators.
Answer:
- Iterable: has `[Symbol.iterator]` that returns an iterator with `next()`.

---

## Arrays / Strings / Objects

Q21. Common array methods and their intent?
Answer:
- `map`, `filter`, `reduce`, `some`, `every`, `find`, `flat`, `flatMap`, `sort`.
```js
[1,2,3].reduce((a,b)=>a+b,0); // 6
```

---

Q22. Stable sort pitfalls?
Answer:
- Default `Array.prototype.sort()` sorts strings; supply comparator for numbers.
```js
[10,2].sort((a,b)=>a-b); // [2,10]
```

---

Q23. How to remove duplicates?
Answer:
```js
const uniq = [...new Set(arr)];
```

---

Q24. Difference between `slice` and `splice`?
Answer:
- `slice` returns copy (immutable); `splice` mutates array.

---

Q25. How to shallow-compare objects?
Answer:
```js
const shallowEqual = (a,b) =>
  a === b || (Object.keys(a).length === Object.keys(b).length &&
   Object.keys(a).every(k => a[k] === b[k]));
```

---

Q26. How to merge objects with defaults?
Answer:
```js
const cfg = { ...defaults, ...overrides };
```

---

Q27. Convert array of objects to a map by id.
Answer:
```js
const byId = Object.fromEntries(arr.map(x => [x.id, x]));
```

---

Q28. String padding and trimming?
Answer:
```js
"7".padStart(3,'0'); // "007"
"  hi  ".trim(); // "hi"
```

---

Q29. Template literal multi-line strings?
Answer:
```js
const s = `line1
line2`;
```

---

Q30. Safe property access with defaults?
Answer:
```js
const city = user?.address?.city ?? 'Unknown';
```

---

## Functions & Patterns

Q31. Implement debounce.
Answer:
```js
const debounce = (fn, wait=200) => {
  let t;
  return (...args) => { clearTimeout(t); t = setTimeout(() => fn(...args), wait); };
};
```

---

Q32. Implement throttle (trailing).
Answer:
```js
const throttle = (fn, wait=200) => {
  let last=0, timer;
  return (...args) => {
    const now = Date.now(), rem = wait - (now - last);
    if (rem <= 0) { last = now; fn(...args); }
    else if (!timer) timer = setTimeout(() => { timer=null; last=Date.now(); fn(...args); }, rem);
  };
};
```

---

Q33. Implement memoize.
Answer:
```js
const memoize = (fn) => {
  const cache = new Map();
  return (...args) => {
    const k = JSON.stringify(args);
    if (cache.has(k)) return cache.get(k);
    const v = fn(...args);
    cache.set(k, v);
    return v;
  };
};
```

---

Q34. Currying example.
Answer:
```js
const curry = f => (a=>b=>c=>f(a,b,c));
```

---

Q35. Compose functions (right-to-left).
Answer:
```js
const compose = (...fns) => x => fns.reduceRight((v,f)=>f(v), x);
```

---

Q36. Partial application vs currying?
Answer:
- Partial: fix some args.
- Currying: transform to unary chain.

---

Q37. Pub-Sub pattern mini-impl.
Answer:
```js
const createBus = () => {
  const m = new Map();
  return {
    on(e,fn){ (m.get(e)??m.set(e,[]).get(e)).push(fn); },
    emit(e,d){ (m.get(e)||[]).forEach(fn=>fn(d)); }
  };
};
```

---

Q38. Factory vs Constructor vs Class?
Answer:
- Factory: returns object.
- Constructor: used with `new`.
- Class: sugar over prototypes/constructors.

---

Q39. Explain immutability patterns.
Answer:
- Copy-on-write using spread, `map`, `filter`, `structuredClone`, libraries like Immer.

---

Q40. Tail call optimization in JS?
Answer:
- Spec defines proper tail calls but most engines don’t optimize reliably; avoid relying on it.

---

## Async & Event Loop

Q41. Microtask vs macrotask?
Answer:
- Micro: promise callbacks; Macro: timers, I/O.
- Microtasks run before next macrotask.
```js
setTimeout(()=>console.log(1));
Promise.resolve().then(()=>console.log(2));
// 2 then 1
```

---

Q42. How to run promises in parallel with `async/await`?
Answer:
```js
const [a,b] = await Promise.all([fa(), fb()]);
```

---

Q43. Handle error in `async/await`?
Answer:
```js
try { await f(); } catch (e) { /* handle */ }
```

---

Q44. `Promise.all` vs `allSettled` vs `race` vs `any`?
Answer:
- `all`: reject on first error.
- `allSettled`: never rejects.
- `race`: first settled.
- `any`: first fulfilled.

---

Q45. Cancel a fetch request.
Answer:
```js
const c = new AbortController();
fetch(url, { signal: c.signal });
c.abort();
```

---

Q46. Retry with exponential backoff.
Answer:
```js
const sleep = ms => new Promise(r=>setTimeout(r,ms));
async function fetchRetry(url, times=3, base=200){
  try {
    const r = await fetch(url);
    if(!r.ok) throw new Error(r.statusText);
    return r;
  } catch(e){
    if(!times) throw e;
    await sleep(base * 2**(3-times));
    return fetchRetry(url, times-1, base);
  }
}
```

---

Q47. What is the job queue?
Answer:
- Queue of microtasks processed after current call stack, before next macrotask.

---

Q48. Difference between `then` chaining and `await`?
Answer:
- Semantically same; `await` improves readability; both schedule microtasks.

---

Q49. Promise combinator for “at least N succeed”?
Answer:
- Implement custom combinator or use `allSettled` and count fulfilled.

---

Q50. Prevent unhandled promise rejections?
Answer:
- Always return/await promises and catch errors; in Node, handle `unhandledRejection`.

---

## DOM & Browser APIs

Q51. Efficiently add many DOM nodes?
Answer:
- Use `DocumentFragment`, batch updates, avoid layout thrashing.
```js
const frag = document.createDocumentFragment();
for(let i=0;i<1000;i++){ const li=document.createElement('li'); frag.append(li); }
ul.append(frag);
```

---

Q52. Event delegation—why?
Answer:
- Fewer listeners, handles dynamic elements via bubbling/capture.
```js
list.addEventListener('click', e=>{
  const item = e.target.closest('.item');
  if(item) /* handle */
});
```

---

Q53. Prevent default and stop propagation?
Answer:
```js
e.preventDefault();
e.stopPropagation();
```

---

Q54. Passive listeners?
Answer:
- `{ passive: true }` for scroll/touch; improves performance.

---

Q55. Read vs write layout separately?
Answer:
- Batch reads then writes; use `requestAnimationFrame` to avoid thrashing.

---

Q56. Lazy-load images with IntersectionObserver.
Answer:
```js
const io = new IntersectionObserver(es=>es.forEach(e=>{
  if (e.isIntersecting){ const img=e.target; img.src=img.dataset.src; io.unobserve(img); }
}));
document.querySelectorAll('img[data-src]').forEach(img=>io.observe(img));
```

---

Q57. Use `dataset` API?
Answer:
```js
el.dataset.userId = '42';
```

---

Q58. Security: XSS-safe insertion?
Answer:
- Use `textContent` not `innerHTML` for user input; sanitize HTML if needed.

---

Q59. Clipboard API example.
Answer:
```js
await navigator.clipboard.writeText('hello');
```

---

Q60. Single Page App “back” handling?
Answer:
- Use History API: `pushState`, `popstate` event.

---

## Storage & Caching

Q61. `localStorage` vs `sessionStorage` vs IndexedDB?
Answer:
- local: persistent per origin; session: per tab; IndexedDB: async, large structured data.

---

Q62. Cache API usage (service worker)?
Answer:
```js
const cache = await caches.open('v1');
await cache.put('/data.json', new Response(JSON.stringify({a:1})));
```

---

Q63. Service worker lifecycle gotcha?
Answer:
- `install` → `activate`; need `clients.claim()` and `skipWaiting()` carefully.

---

Q64. ETag / If-None-Match benefit?
Answer:
- Saves bandwidth with conditional requests; server-managed caching.

---

Q65. Storing tokens securely?
Answer:
- Prefer HTTP-only cookies with SameSite/secure; avoid localStorage for sensitive tokens.

---

## Modules & Tooling

Q66. ESM vs CommonJS?
Answer:
- ESM: `import/export`, static, tree-shakeable.
- CJS: `require/module.exports`, dynamic.

---

Q67. Default vs named exports?
Answer:
```js
export default function(){}
export const A = 1;
```

---

Q68. Dynamic import?
Answer:
```js
const mod = await import('./math.js');
```

---

Q69. Tree shaking tips?
Answer:
- Use ESM, avoid side effects, mark `"sideEffects": false` when safe.

---

Q70. Source maps?
Answer:
- Map compiled code back to source for debugging.

---

## Performance

Q71. Avoid long tasks?
Answer:
- Chunk work with `requestIdleCallback`/`setTimeout`, web workers for CPU-heavy tasks.

---

Q72. Minimize reflows/repaints?
Answer:
- Class toggles, transform/opacity animations, `will-change` (carefully), measure then mutate.

---

Q73. Code-splitting examples?
Answer:
- Route-based dynamic import, component-level lazy loading.

---

Q74. Preload vs prefetch?
Answer:
- Preload = necessary now; Prefetch = maybe later.

---

Q75. Avoid memory leaks in SPA?
Answer:
- Remove event listeners, clear timers, abort fetches, avoid stale references.

---

## Testing

Q76. Unit test a pure function (Jest/Vitest).
Answer:
```js
import { sum } from './sum';
test('sum', ()=> expect(sum(2,3)).toBe(5));
```

---

Q77. Mock fetch.
Answer:
```js
global.fetch = jest.fn(()=>Promise.resolve({ ok:true, json:()=>Promise.resolve({a:1}) }));
```

---

Q78. Snapshot testing caveat?
Answer:
- Easy to overuse; update snapshots intentionally; focus on behavior.

---

Q79. Testing async with `await`.
Answer:
```js
await expect(doAsync()).resolves.toBe('ok');
```

---

Q80. Coverage thresholds in CI?
Answer:
- Configure in `package.json`/jest config to enforce minimums.

---

## Node.js Basics

Q81. Event-driven architecture in Node?
Answer:
- Single-threaded event loop with async I/O; offload CPU to workers when needed.

---

Q82. Streams—why use them?
Answer:
- Process data chunk-by-chunk; reduce memory.
```js
fs.createReadStream('a.txt').pipe(fs.createWriteStream('b.txt'));
```

---

Q83. Cluster vs Worker Threads?
Answer:
- Cluster: multi-process for scalability; Workers: threads for CPU-bound tasks.

---

Q84. `require` ESM interop pitfall?
Answer:
- Mixing ESM/CJS requires correct extensions and `type` field config.

---

Q85. Graceful shutdown in Node?
Answer:
- Listen for `SIGINT/SIGTERM`, close server, drain connections.
```js
process.on('SIGTERM', ()=> server.close(()=>process.exit(0)));
```

---

Q86. Environment variables best practices?
Answer:
- `.env` with schema validation; never commit secrets; use process manager (PM2).

---

Q87. Handling uncaught errors?
Answer:
- `process.on('uncaughtException')` & `unhandledRejection` for logging; crash fast if unrecoverable.

---

Q88. Rate limiting strategies?
Answer:
- Token bucket, fixed window, sliding window; Redis for distributed counters.

---

Q89. Input validation?
Answer:
- Validate at boundaries; libraries like Zod/Yup/Joi.

---

Q90. Logging best practices?
Answer:
- Structured logs (JSON), log levels, correlation IDs.

---

## TypeScript (Nice-to-have)

Q91. Structural typing?
Answer:
- Compatibility by shape, not nominal types.

---

Q92. Union vs Intersection?
Answer:
- Union `A|B`: either; Intersection `A&B`: both.

---

Q93. Type narrowing?
Answer:
- `typeof`, `in`, `instanceof`, user-defined type guards.
```ts
function isNum(x:any): x is number { return typeof x === 'number'; }
```

---

Q94. Generics with constraints.
Answer:
```ts
function pick<T extends object, K extends keyof T>(o:T, k:K){ return o[k]; }
```

---

Q95. `unknown` vs `any`?
Answer:
- `unknown` must be narrowed; `any` disables checking.

---

## Security / Misc

Q96. CSRF vs XSS?
Answer:
- CSRF: cross-site request forgery; XSS: script injection. Use SameSite cookies, CSRF tokens, sanitize inputs.

---

Q97. CORS—what is it?
Answer:
- Browser policy; servers send `Access-Control-Allow-*` headers to permit cross-origin requests.

---

Q98. Content Security Policy (CSP)?
Answer:
- HTTP header controlling allowed sources to mitigate XSS.

---

Q99. WebSockets vs SSE vs Polling?
Answer:
- WS: bi-directional; SSE: server→client only; Polling: periodic HTTP.

---

Q100. Intl API usage example.
Answer:
```js
new Intl.NumberFormat('en-IN', { style:'currency', currency:'INR' }).format(1234.5);
```

---

## Code Snippet Drills

Q101. Implement `once` utility.
Answer:
```js
const once = (fn) => {
  let done=false, res;
  return (...args)=> done ? res : (done=true, res=fn(...args));
};
```

---

Q102. LRU cache (tiny).
Answer:
```js
class LRU {
  constructor(cap=100){ this.cap=cap; this.map=new Map(); }
  get(k){ if(!this.map.has(k)) return; const v=this.map.get(k); this.map.delete(k); this.map.set(k,v); return v; }
  set(k,v){ if(this.map.has(k)) this.map.delete(k); this.map.set(k,v); if(this.map.size>this.cap) this.map.delete(this.map.keys().next().value); }
}
```

---

Q103. Flatten 1 level.
Answer:
```js
const flat1 = arr => arr.reduce((a,x)=>a.concat(x), []);
```

---

Q104. Deep flatten (recursive).
Answer:
```js
const flatDeep = (arr) => arr.reduce((a,x)=> a.concat(Array.isArray(x)? flatDeep(x): x), []);
```

---

Q105. Group by key.
Answer:
```js
const groupBy = (arr, key) => arr.reduce((m,x)=>((m[x[key]]??=[]).push(x),m),{});
```

---

Q106. Unique by key.
Answer:
```js
const uniqBy = (arr, key) => [...new Map(arr.map(x=>[x[key], x])).values()];
```

---

Q107. Compose async functions.
Answer:
```js
const composeAsync = (...fns) => x => fns.reduceRight((p, f)=> p.then(f), Promise.resolve(x));
```

---

Q108. Limit concurrency.
Answer:
```js
async function pLimit(tasks, limit=3){
  const res=[]; let i=0, active=0;
  return new Promise((resolve,reject)=>{
    const run=()=>{
      if(i===tasks.length && active===0) return resolve(res);
      while(active<limit && i<tasks.length){
        const cur=tasks[i++](); active++;
        cur.then(v=>res.push(v)).catch(reject).finally(()=>{ active--; run(); });
      }
    };
    run();
  });
}
```

---

Q109. Safe JSON parse.
Answer:
```js
const safeJSON = (s, fallback=null) => { try { return JSON.parse(s); } catch { return fallback; } };
```

---

Q110. Emitter (EventTarget-based).
Answer:
```js
const emitter = new EventTarget();
const onMsg = e => console.log(e.detail);
emitter.addEventListener('msg', onMsg);
emitter.dispatchEvent(new CustomEvent('msg', { detail: 42 }));
emitter.removeEventListener('msg', onMsg);
```

---

Q111. Binary search.
Answer:
```js
function binSearch(arr, x){
  let l=0, r=arr.length-1;
  while(l<=r){
    const m = (l+r)>>1;
    if(arr[m]===x) return m;
    arr[m]<x ? l=m+1 : r=m-1;
  }
  return -1;
}
```

---

Q112. Shuffle (Fisher–Yates).
Answer:
```js
function shuffle(a){
  for(let i=a.length-1;i>0;i--){
    const j = Math.floor(Math.random()*(i+1));
    [a[i],a[j]]=[a[j],a[i]];
  }
  return a;
}
```

---

Q113. Deep get.
Answer:
```js
const deepGet = (obj, path) => path.split('.').reduce((o,k)=>o?.[k], obj);
```

---

Q114. Deep set (immutable).
Answer:
```js
const deepSet = (obj, path, val) =>
  path.split('.').reduceRight((acc,k,i,arr)=> ({ [arr[i-1]??k]: acc }), val);
```

---

Q115. Range generator.
Answer:
```js
function* range(a,b,step=1){ for(let x=a; x<=b; x+=step) yield x; }
```

---

Q116. Timeout promise.
Answer:
```js
const withTimeout = (p, ms) => Promise.race([p, new Promise((_,rej)=>setTimeout(()=>rej(new Error('Timeout')), ms))]);
```

---

Q117. Safe `toNumber`.
Answer:
```js
const toNumber = x => {
  const n = Number(x);
  if (Number.isNaN(n)) throw new TypeError('Not a number');
  return n;
};
```

---

Q118. Compare semantic versions.
Answer:
```js
const cmpSemver = (a,b)=>{
  const pa = a.split('.').map(Number), pb=b.split('.').map(Number);
  for(let i=0;i<3;i++){ if(pa[i]!==pb[i]) return pa[i]-pb[i]; }
  return 0;
};
```

---

Q119. Sleep helper.
Answer:
```js
const sleep = ms => new Promise(r=>setTimeout(r, ms));
```

---

Q120. Detect environment (browser vs Node).
Answer:
```js
const isBrowser = typeof window !== 'undefined' && typeof window.document !== 'undefined';
const isNode = typeof process !== 'undefined' && process.versions?.node;
```

---
