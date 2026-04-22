# RxJS Operators Cheatsheet - Interview Guide

A comprehensive guide to essential RxJS operators with practical examples for Angular development and interview preparation.

---

## Table of Contents
1. [Creation Operators](#creation-operators)
2. [Transformation Operators](#transformation-operators)
3. [Filtering Operators](#filtering-operators)
4. [Combination Operators](#combination-operators)
5. [Error Handling Operators](#error-handling-operators)
6. [Utility Operators](#utility-operators)
7. [Practical Examples in Components](#practical-examples-in-components)

---

## Creation Operators

### 1. **of()**
Creates an observable that emits the arguments as a sequence and then completes.

```typescript
// Basic usage
of(1, 2, 3, 4, 5).subscribe(val => console.log(val));
// Output: 1, 2, 3, 4, 5

// With multiple types
of({ name: 'John' }, 'string', 42).subscribe(val => console.log(val));

// Use case: Creating observable from fixed values
const mockUser$ = of({ id: 1, name: 'Alice' });
```

---

### 2. **from()**
Converts an array, promise, or iterable into an observable.

```typescript
// From array
from([1, 2, 3, 4, 5]).subscribe(val => console.log(val));

// From promise
const promise = Promise.resolve('Hello');
from(promise).subscribe(val => console.log(val));
// Output: Hello

// From string (iterable)
from('Hello').subscribe(val => console.log(val));
// Output: H, e, l, l, o

// Use case: Convert API response array to observable stream
const users$ = from(httpClient.get<User[]>('/api/users'));
```

---

### 3. **interval()**
Emits sequential numbers at fixed intervals.

```typescript
// Emit numbers every 1000ms (1 second)
interval(1000).subscribe(val => console.log(val));
// Output: 0, 1, 2, 3, 4... (continuously)

// Use case: Poll API every 5 seconds
const polling$ = interval(5000).pipe(
  switchMap(() => this.http.get('/api/data'))
);
```

---

### 4. **timer()**
Emits a single value after a specified delay, optionally continues at intervals.

```typescript
// Emit after 2 seconds
timer(2000).subscribe(() => console.log('Delayed emission'));

// Emit after 2 seconds, then every 1 second
timer(2000, 1000).subscribe(val => console.log(val));
// Output (after 2s): 0, (after 1s more) 1, (after 1s more) 2...

// Use case: Debounce user input with delay
const debounced$ = timer(300).pipe(
  switchMap(() => this.http.post('/api/search', searchTerm))
);
```

---

### 5. **range()**
Creates an observable that emits a range of sequential integers.

```typescript
// Emit numbers from 1 to 5
range(1, 5).subscribe(val => console.log(val));
// Output: 1, 2, 3, 4, 5

// Use case: Generate pagination array
const pages$ = range(1, 10).pipe(
  map(page => this.http.get(`/api/users?page=${page}`))
);
```

---

### 6. **throwError()**
Creates an observable that immediately errors.

```typescript
throwError(() => new Error('Something went wrong')).subscribe({
  next: (val) => console.log(val),
  error: (err) => console.error(err)
});

// Use case: Validate and throw error
const validateUser$ = this.user$.pipe(
  switchMap(user => 
    user.id ? of(user) : throwError(() => new Error('Invalid user'))
  )
);
```

---

## Transformation Operators

### 7. **map()**
Transforms each emitted value using a projection function.

```typescript
// Simple transformation
of(1, 2, 3).pipe(
  map(val => val * 2)
).subscribe(val => console.log(val));
// Output: 2, 4, 6

// Transform object
this.users$.pipe(
  map(user => user.name)
).subscribe(name => console.log(name));

// Use case: Transform API response
this.http.get<User>('/api/user').pipe(
  map(user => ({
    ...user,
    displayName: `${user.firstName} ${user.lastName}`
  }))
).subscribe(enrichedUser => console.log(enrichedUser));
```

---

### 8. **switchMap()**
Flattens higher-order observables by switching to a new inner observable, unsubscribing from the previous one.

```typescript
// When input changes, get new data
this.searchTerm$.pipe(
  switchMap(term => this.http.get(`/api/search?q=${term}`))
).subscribe(results => console.log(results));

// Cancel previous request when new search term arrives
this.userIdChanged$.pipe(
  switchMap(userId => this.http.get(`/api/user/${userId}`))
).subscribe(user => console.log(user));

// Use case: Handle route parameter changes
this.route.params.pipe(
  switchMap(params => this.http.get(`/api/posts/${params.id}`))
).subscribe(post => console.log(post));
```

---

### 9. **mergeMap() / flatMap()**
Flattens higher-order observables, maintains multiple subscriptions.

```typescript
// Process multiple requests in parallel
this.uploadFiles$.pipe(
  mergeMap(file => this.uploadFile(file))
).subscribe(response => console.log('File uploaded:', response));

// Limit concurrent subscriptions
this.uploadFiles$.pipe(
  mergeMap(file => this.uploadFile(file), 3) // Max 3 concurrent
).subscribe(response => console.log(response));

// Use case: Handle multiple form submissions
this.submitForm$.pipe(
  mergeMap(formData => this.http.post('/api/submit', formData))
).subscribe(result => console.log(result));
```

---

### 10. **concatMap()**
Flattens higher-order observables, processes sequentially (one after another).

```typescript
// Process requests in order
this.tasks$.pipe(
  concatMap(task => this.processTask(task))
).subscribe(result => console.log('Task completed:', result));

// Use case: Sequential API calls
this.userIds$.pipe(
  concatMap(userId => this.http.get(`/api/user/${userId}`))
).subscribe(user => console.log(user)); // Users arrive in order
```

---

### 11. **exhaustMap()**
Flattens higher-order observables, ignores new emissions while previous is still active.

```typescript
// Ignore clicks while request is pending
this.buttonClick$.pipe(
  exhaustMap(() => this.http.get('/api/data'))
).subscribe(data => console.log(data));

// Use case: Prevent duplicate form submissions
this.formSubmit$.pipe(
  exhaustMap(formData => this.http.post('/api/save', formData))
).subscribe(response => console.log(response));
```

---

### 12. **scan()**
Applies an accumulator function over time, emitting each intermediate result.

```typescript
// Running total
of(1, 2, 3, 4, 5).pipe(
  scan((acc, val) => acc + val, 0)
).subscribe(val => console.log(val));
// Output: 1, 3, 6, 10, 15

// Use case: Shopping cart - running total
this.itemAdded$.pipe(
  scan((total, item) => total + item.price, 0)
).subscribe(cartTotal => console.log('Total:', cartTotal));

// Accumulate items in array
this.newMessages$.pipe(
  scan((messages, newMsg) => [...messages, newMsg], [])
).subscribe(allMessages => console.log(allMessages));
```

---

### 13. **reduce()**
Applies an accumulator function and emits only the final result.

```typescript
// Final sum only
of(1, 2, 3, 4, 5).pipe(
  reduce((acc, val) => acc + val, 0)
).subscribe(val => console.log(val));
// Output: 15 (only once, after completion)

// Use case: Calculate total from API response
this.getTransactions().pipe(
  reduce((total, transaction) => total + transaction.amount, 0)
).subscribe(totalAmount => console.log('Total:', totalAmount));
```

---

### 14. **pluck()**
Extracts a single property from each emitted object.

```typescript
this.users$.pipe(
  pluck('name')
).subscribe(name => console.log(name));

// Nested property
this.users$.pipe(
  pluck('address', 'street')
).subscribe(street => console.log(street));
```

---

## Filtering Operators

### 15. **filter()**
Only emits values that pass a predicate function.

```typescript
// Filter even numbers
of(1, 2, 3, 4, 5, 6).pipe(
  filter(val => val % 2 === 0)
).subscribe(val => console.log(val));
// Output: 2, 4, 6

// Use case: Filter valid users
this.users$.pipe(
  filter(user => user.isActive && user.role === 'admin')
).subscribe(admin => console.log(admin));
```

---

### 16. **take()**
Emits only the first n values and then completes.

```typescript
// Take first 3 values
of(1, 2, 3, 4, 5).pipe(
  take(3)
).subscribe(val => console.log(val));
// Output: 1, 2, 3

// Use case: Get first result
this.http.get('/api/search').pipe(
  take(1)
).subscribe(result => console.log(result));
```

---

### 17. **skip()**
Skips the first n emitted values.

```typescript
// Skip first 2 values
of(1, 2, 3, 4, 5).pipe(
  skip(2)
).subscribe(val => console.log(val));
// Output: 3, 4, 5

// Use case: Skip initial value
this.form.valueChanges.pipe(
  skip(1) // Skip initial value, only user changes
).subscribe(value => console.log(value));
```

---

### 18. **takeWhile()**
Emits values while predicate is true, then completes.

```typescript
of(1, 2, 3, 4, 5).pipe(
  takeWhile(val => val < 4)
).subscribe(val => console.log(val));
// Output: 1, 2, 3

// Use case: Get data until condition met
this.requests$.pipe(
  takeWhile(request => !request.isError)
).subscribe(request => console.log(request));
```

---

### 19. **skipWhile()**
Skips values while predicate is true, then emits the rest.

```typescript
of(1, 2, 3, 4, 5).pipe(
  skipWhile(val => val < 3)
).subscribe(val => console.log(val));
// Output: 3, 4, 5

// Use case: Skip loading state
this.data$.pipe(
  skipWhile(data => data.isLoading)
).subscribe(loadedData => console.log(loadedData));
```

---

### 20. **distinct()**
Emits only distinct/unique values.

```typescript
// Remove duplicates
of(1, 2, 2, 3, 3, 3, 4).pipe(
  distinct()
).subscribe(val => console.log(val));
// Output: 1, 2, 3, 4

// Use case: Track unique user IDs
this.userIdClicks$.pipe(
  distinct()
).subscribe(uniqueId => console.log('Unique click:', uniqueId));

// Distinct by property
this.users$.pipe(
  distinct(user => user.email)
).subscribe(uniqueUser => console.log(uniqueUser));
```

---

### 21. **distinctUntilChanged()**
Emits only when the value changes from the previous emission.

```typescript
// Only emit when value changes
of(1, 1, 2, 2, 3, 1).pipe(
  distinctUntilChanged()
).subscribe(val => console.log(val));
// Output: 1, 2, 3, 1

// Use case: Prevent duplicate form status updates
this.form.statusChanges.pipe(
  distinctUntilChanged()
).subscribe(status => console.log('Status changed:', status));
```

---

### 22. **debounceTime()**
Waits for silence (no emissions) for the specified duration before emitting.

```typescript
// Wait 300ms after user stops typing
this.inputValue$.pipe(
  debounceTime(300),
  switchMap(value => this.http.get(`/api/search?q=${value}`))
).subscribe(results => console.log(results));

// Use case: Search input
this.searchInput.valueChanges.pipe(
  debounceTime(500),
  switchMap(term => this.http.get(`/api/search/${term}`))
).subscribe(results => this.results = results);
```

---

### 23. **throttleTime()**
Emits at most once per specified interval.

```typescript
// At most one emission per 1 second
this.windowResize$.pipe(
  throttleTime(1000)
).subscribe(() => console.log('Resized'));

// Use case: Scroll event
window.addEventListener('scroll', () => {
  scrollEvents$.pipe(
    throttleTime(1000) // Update at most every 1 second
  ).subscribe(() => this.onScroll());
});
```

---

## Combination Operators

### 24. **merge()**
Combines multiple observables into one, emitting all values from all observables.

```typescript
// Combine multiple event streams
merge(
  this.buttonClick$,
  this.formSubmit$,
  this.apiResponse$
).subscribe(event => console.log('Event:', event));

// Use case: Handle multiple user actions
this.saveButton$ = merge(
  this.saveClick$,
  this.autoSave$,
  this.formStatusChange$
).pipe(
  switchMap(() => this.http.post('/api/save', this.form.value))
);
```

---

### 25. **concat()**
Concatenates multiple observables, subscribing to each one after the previous completes.

```typescript
// Sequential combination
concat(
  of('first'),
  of('second'),
  of('third')
).subscribe(val => console.log(val));
// Output: first, second, third

// Use case: Sequential API calls
concat(
  this.http.get('/api/user'),
  this.http.get('/api/preferences'),
  this.http.get('/api/settings')
).subscribe(data => console.log(data));
```

---

### 26. **combineLatest()**
Combines the latest values from multiple observables. Emits only after all observables have emitted at least once.

```typescript
// Wait for all observables to emit
combineLatest([
  this.form.get('firstName').valueChanges.startWith(''),
  this.form.get('lastName').valueChanges.startWith('')
]).subscribe(([firstName, lastName]) => {
  console.log(`Name: ${firstName} ${lastName}`);
});

// Use case: Combine multiple filters
this.filteredUsers$ = combineLatest([
  this.roleFilter$,
  this.departmentFilter$,
  this.searchTerm$
]).pipe(
  switchMap(([role, dept, search]) => 
    this.http.get('/api/users', { 
      params: { role, dept, search } 
    })
  )
);
```

---

### 27. **zip()**
Combines values from multiple observables at corresponding indices.

```typescript
// Pair up emissions
zip(
  of(1, 2, 3),
  of('a', 'b', 'c')
).subscribe(([num, letter]) => console.log(`${num}${letter}`));
// Output: 1a, 2b, 3c

// Use case: Combine file uploads with responses
zip(
  this.files$,
  this.uploadResponses$
).subscribe(([file, response]) => {
  console.log(`${file.name}: uploaded successfully`);
});
```

---

### 28. **withLatestFrom()**
Combines with the latest value from another observable, but doesn't trigger on that source.

```typescript
// Only emit when source emits, but include latest from other
this.buttonClick$.pipe(
  withLatestFrom(this.form.valueChanges.startWith({})),
  map(([click, formValue]) => formValue)
).subscribe(data => this.save(data));

// Use case: Get latest user data when button clicked
this.submitButton$.pipe(
  withLatestFrom(this.userData$),
  switchMap(([_, user]) => this.http.post('/api/submit', user))
).subscribe(response => console.log(response));
```

---

## Error Handling Operators

### 29. **catchError()**
Catches errors and provides recovery.

```typescript
// Basic error catching
this.http.get('/api/data').pipe(
  catchError(error => {
    console.error('Error:', error);
    return of([]); // Return fallback value
  })
).subscribe(data => console.log(data));

// Use case: Provide default value on error
this.userData$ = this.http.get('/api/user').pipe(
  catchError(error => {
    console.error('Failed to load user:', error);
    return of({ name: 'Guest', role: 'user' });
  })
);

// Log error and rethrow
this.http.get('/api/data').pipe(
  catchError(error => {
    console.error('API Error:', error);
    return throwError(() => error);
  })
).subscribe(
  data => console.log(data),
  error => this.showErrorToast(error)
);
```

---

### 30. **retry()**
Retries a failed observable.

```typescript
// Retry 3 times on error
this.http.get('/api/data').pipe(
  retry(3)
).subscribe(
  data => console.log(data),
  error => console.error('Failed after 3 retries:', error)
);

// Retry with delay
this.http.get('/api/data').pipe(
  retry({
    count: 3,
    delay: 1000 // 1 second between retries
  })
).subscribe(data => console.log(data));

// Use case: API call with exponential backoff
this.http.get('/api/user').pipe(
  retry({
    count: 3,
    delay: (error, retryCount) => timer(Math.pow(2, retryCount) * 1000)
  })
).subscribe(user => console.log(user));
```

---

### 31. **timeout()**
Throws an error if the source doesn't emit within a specified time.

```typescript
// Throw error if no value within 5 seconds
this.http.get('/api/data').pipe(
  timeout(5000),
  catchError(error => {
    console.error('Request timeout');
    return of([]);
  })
).subscribe(data => console.log(data));

// Use case: API request with timeout
this.search$.pipe(
  switchMap(term => 
    this.http.get(`/api/search?q=${term}`).pipe(
      timeout(3000),
      catchError(() => of([]))
    )
  )
).subscribe(results => this.results = results);
```

---

### 32. **finalize() / finally()**
Executes a function when observable completes or errors.

```typescript
// Execute cleanup code
this.http.get('/api/data').pipe(
  finalize(() => console.log('Request completed'))
).subscribe(data => console.log(data));

// Use case: Hide loading spinner
this.data$ = this.http.get('/api/data').pipe(
  tap(() => this.isLoading = true),
  finalize(() => this.isLoading = false)
);
```

---

## Utility Operators

### 33. **tap() / do()**
Performs side effects without affecting the data stream.

```typescript
// Log values without changing them
of(1, 2, 3).pipe(
  tap(val => console.log('Before:', val)),
  map(val => val * 2),
  tap(val => console.log('After:', val))
).subscribe(val => console.log('Final:', val));

// Use case: Debug and log
this.userData$ = this.http.get('/api/user').pipe(
  tap(user => console.log('User loaded:', user)),
  tap(user => this.trackUserLoad(user)),
  tap(user => localStorage.setItem('user', JSON.stringify(user)))
);
```

---

### 34. **startWith()**
Emits a specified value before the source begins emitting.

```typescript
// Start with initial value
this.form.statusChanges.pipe(
  startWith('INVALID'), // Initial status
  filter(status => status === 'VALID')
).subscribe(status => console.log('Form is valid'));

// Use case: Show default data immediately
this.filteredItems$ = this.searchTerm$.pipe(
  startWith(''),
  switchMap(term => this.http.get(`/api/search?q=${term}`))
);
```

---

### 35. **endWith()**
Emits specified value(s) before completing.

```typescript
of(1, 2, 3).pipe(
  endWith(4, 5)
).subscribe(val => console.log(val));
// Output: 1, 2, 3, 4, 5

// Use case: Add completion message
this.messages$ = this.getMessages().pipe(
  endWith({ type: 'system', text: 'No more messages' })
);
```

---

### 36. **delay()**
Delays emissions by a specified duration.

```typescript
// Delay all emissions by 2 seconds
of(1, 2, 3).pipe(
  delay(2000)
).subscribe(val => console.log(val)); // Logs after 2 seconds

// Use case: Debounce with delay
this.autoSave$ = this.form.valueChanges.pipe(
  debounceTime(500),
  delay(300),
  switchMap(value => this.http.post('/api/save', value))
);
```

---

### 37. **shareReplay()**
Shares a single subscription among multiple subscribers and replays past values.

```typescript
// One subscription, shared with all subscribers
const sharedData$ = this.http.get('/api/data').pipe(
  shareReplay(1) // Replay last 1 value
);

sharedData$.subscribe(data => console.log('Subscriber 1:', data));
sharedData$.subscribe(data => console.log('Subscriber 2:', data));
// Only one HTTP request made

// Use case: Angular resolver with caching
this.userData$ = this.http.get('/api/user').pipe(
  shareReplay(1)
);
```

---

### 38. **share()**
Shares a single subscription among multiple subscribers (no replay).

```typescript
const shared$ = this.clickEvents$.pipe(
  share()
);

shared$.subscribe(event => console.log('Subscriber 1:', event));
shared$.subscribe(event => console.log('Subscriber 2:', event));
// One subscription, no replay
```

---

### 39. **publishReplay() / refCount()**
Publishes with replay buffer and automatically connects/disconnects.

```typescript
const cached$ = this.http.get('/api/data').pipe(
  publishReplay(1),
  refCount()
);
```

---

### 40. **toArray()**
Collects all emissions and emits them as a single array.

```typescript
of(1, 2, 3, 4, 5).pipe(
  toArray()
).subscribe(arr => console.log(arr));
// Output: [1, 2, 3, 4, 5]

// Use case: Collect paginated results
this.allResults$ = this.page$.pipe(
  switchMap(page => this.http.get(`/api/data?page=${page}`)),
  toArray()
);
```

---

## Practical Examples in Components

### Example 1: Search with Debounce

```typescript
import { Component, OnInit, OnDestroy } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { FormControl } from '@angular/forms';
import { Subject } from 'rxjs';
import { debounceTime, switchMap, takeUntil, catchError } from 'rxjs/operators';
import { of } from 'rxjs';

@Component({
  selector: 'app-search',
  template: `
    <input [formControl]="searchControl" placeholder="Search...">
    <div *ngIf="results$ | async as results">
      <p *ngFor="let result of results">{{ result.name }}</p>
    </div>
  `
})
export class SearchComponent implements OnInit, OnDestroy {
  searchControl = new FormControl('');
  results$ = this.searchControl.valueChanges.pipe(
    debounceTime(300),
    switchMap(term => this.http.get(`/api/search?q=${term}`)),
    catchError(() => of([]))
  );
  
  private destroy$ = new Subject<void>();

  constructor(private http: HttpClient) {}

  ngOnDestroy() {
    this.destroy$.next();
    this.destroy$.complete();
  }
}
```

---

### Example 2: Auto-Save Form

```typescript
export class FormComponent implements OnInit {
  form = new FormGroup({
    name: new FormControl(''),
    email: new FormControl('')
  });

  constructor(private http: HttpClient) {}

  ngOnInit() {
    this.form.valueChanges.pipe(
      debounceTime(1000),
      switchMap(formValue => 
        this.http.post('/api/save', formValue)
      ),
      takeUntil(this.destroy$)
    ).subscribe(
      () => this.showSavedNotification(),
      (error) => this.showErrorNotification(error)
    );
  }
}
```

---

### Example 3: Load More Pagination

```typescript
export class ListComponent implements OnInit {
  private page$ = new BehaviorSubject<number>(1);
  items$ = this.page$.pipe(
    switchMap(page => this.http.get(`/api/items?page=${page}`)),
    scan((acc, newItems) => [...acc, ...newItems], []),
    shareReplay(1)
  );

  loadMore() {
    this.page$.next(this.page$.value + 1);
  }
}
```

---

### Example 4: Filter Multiple Criteria

```typescript
export class FilterComponent implements OnInit {
  roleFilter$ = new BehaviorSubject<string>('');
  departmentFilter$ = new BehaviorSubject<string>('');
  
  filteredUsers$ = combineLatest([
    this.roleFilter$,
    this.departmentFilter$
  ]).pipe(
    switchMap(([role, dept]) =>
      this.http.get('/api/users', {
        params: { role, department: dept }
      })
    ),
    shareReplay(1)
  );

  onRoleChange(role: string) {
    this.roleFilter$.next(role);
  }

  onDeptChange(dept: string) {
    this.departmentFilter$.next(dept);
  }
}
```

---

### Example 5: Retry with Exponential Backoff

```typescript
export class DataService {
  getData() {
    return this.http.get('/api/data').pipe(
      retry({
        count: 3,
        delay: (error, retryCount) => 
          timer(Math.pow(2, retryCount) * 1000)
      }),
      catchError(error => {
        console.error('Failed after retries:', error);
        return throwError(() => error);
      }),
      timeout(10000)
    );
  }
}
```

---

### Example 6: Prevent Duplicate Submissions

```typescript
export class SubmitComponent {
  private submitButton$ = new Subject<void>();
  
  submit$ = this.submitButton$.pipe(
    exhaustMap(() =>
      this.http.post('/api/submit', this.form.value).pipe(
        tap(() => this.showSuccess()),
        catchError(error => {
          this.showError(error);
          return of(null);
        })
      )
    )
  );

  onSubmit() {
    this.submitButton$.next();
  }
}
```

---

## Quick Reference Table

| Operator | Purpose | Common Use |
|----------|---------|-----------|
| `of()` | Create from values | Fixed values |
| `from()` | Create from array/promise | Arrays, promises |
| `interval()` | Emit at intervals | Polling |
| `map()` | Transform values | Data transformation |
| `switchMap()` | Cancel prev, switch to new | Route changes, search |
| `filter()` | Keep matching values | Validation, filtering |
| `debounceTime()` | Wait for silence | Search input |
| `catchError()` | Handle errors | Error recovery |
| `retry()` | Retry on failure | Network failures |
| `combineLatest()` | Combine latest from sources | Multi-filter |
| `shareReplay()` | Cache and share | HTTP requests |
| `tap()` | Side effects | Logging, debugging |

---

## Tips for Interviews

1. **Understand Hot vs Cold Observables**: Most creation operators (of, from) create cold observables that restart for each subscriber. Use `share()` or `shareReplay()` to make them hot.

2. **Memory Leaks**: Always unsubscribe! Use `takeUntil()` with a destroy subject in components.

3. **Operator Composition**: Chain operators for complex logic. Order matters!

4. **Common Patterns**:
   - Search: `debounceTime` → `switchMap`
   - Pagination: `scan` to accumulate
   - Multiple filters: `combineLatest`
   - Error recovery: `catchError` → `retry`

5. **Performance**: Use `shareReplay(1)` for expensive operations like HTTP calls to avoid duplicate requests.

---

**Last Updated**: April 2026
