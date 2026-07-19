## why base reposrity exists?
```
Easy Testing: You can easily pass a "Fake" OrderRepository into the Controller that just returns dummy JSON data, allowing you to test your business logic in milliseconds without a real database.


```
Question
- 1) What does extends Document mean, what does it contain, and what if we don't use it?
```
What it means: Document is a massive interface provided by Mongoose. When you write <T extends Document>, you are telling TypeScript: "The type T is allowed to have its own custom properties (like name, email), but it must also include everything that a standard Mongoose Document has."

What it contains: Under the hood, a Mongoose Document contains all the MongoDB/Mongoose specific properties and functions. This includes:

Properties: _id, __v (version key), isNew.

Methods: .save(), .remove(), .populate(), .toJSON(), etc.

What happens if you don't do it? If you just wrote class BaseRepository<T>, TypeScript would yell at you on this line: this.model = model;. Mongoose's Model specifically requires a type that looks like a MongoDB document. If T could be anything (like a simple string or a basic object without an _id), Mongoose wouldn't know how to save it to the database, and TypeScript would block the code from compiling to protect you from runtime crashes.


```
- 2) What is the use of protected readonly model: Model<T>;?

```
Every word in this line serves a specific security and architectural purpose:

model: Model<T>: This is the actual variable holding your database connection for this specific entity (e.g., the UserModel that knows how to talk to the users collection in MongoDB).

protected: This is an access modifier.

public means anyone can access it (userRepo.model.find()).

private means only the BaseRepository can use it.

protected is the Goldilocks zone: It means BaseRepository can use it, AND child classes like UserRepository can use it to write custom queries (like this.model.findOne({ email })), but it is hidden from the outside world. This prevents other developers from bypassing your repository and hacking directly into the database logic.

readonly: This guarantees that once the model is set in the constructor, it can never be accidentally overwritten or changed by another piece of code. A UserRepository will always and only point to the User database model.


```
question-
-What does super(UserModel) mean, and why does an abstract class have a constructor?

```

What super() means: When a class extends a parent class, the child inherits everything. But to set up the parent class properly, the child must call super(), which basically means "run the parent's constructor." By doing super(UserModel), the UserRepository takes the Mongoose model and hands it up to the BaseRepository so it can be assigned to this.model.

Yes, you inherit the methods: By calling super(), UserRepository successfully sets up the base class, meaning your user repository instantly gains access to .create(), .update(), .delete(), and .findById() without you having to type them out again.

Why does an Abstract class have a constructor if it can't be instantiated? Think of an abstract class like a blueprint for a house, and the constructor as the foundation. You can't live in a blueprint (you can't do new BaseRepository()). However, when you finally build a real house from that blueprint (new UserRepository()), you still have to pour the foundation. The abstract class's constructor is just a set of instructions that forces any child class to provide the necessary tools (in this case, the Mongoose Model) before the child can be created.

```

Base reposiroty
```
import { Model, Document, UpdateQuery } from 'mongoose';

// 1. Define the Interface Contract
export interface IBaseRepository<T> {
  create(item: Partial<T>): Promise<T>;
  update(id: string, item: Partial<T>): Promise<T | null>;
  delete(id: string): Promise<boolean>;
  findById(id: string): Promise<T | null>;
}

// 2. Implement the Generic Abstract Class
export abstract class BaseRepository<T extends Document> implements IBaseRepository<T> {
  // 'protected' allows classes extending this to access the raw Mongoose model if needed
  protected readonly model: Model<T>;

  constructor(model: Model<T>) {
    this.model = model;
  }

  async create(item: Partial<T>): Promise<T> {
    return await this.model.create(item);
  }

  async update(id: string, item: Partial<T>): Promise<T | null> {
    // { new: true } tells Mongoose to return the modified document rather than the old one
    return await this.model.findByIdAndUpdate(id, item as UpdateQuery<T>, { new: true }).exec();
  }

  async delete(id: string): Promise<boolean> {
    const result = await this.model.findByIdAndDelete(id).exec();
    return result !== null;
  }

  async findById(id: string): Promise<T | null> {
    return await this.model.findById(id).exec();
  }
}
 in golang

 import { Model, Document, UpdateQuery } from 'mongoose';

// 1. Define the Interface Contract
export interface IBaseRepository<T> {
  create(item: Partial<T>): Promise<T>;
  update(id: string, item: Partial<T>): Promise<T | null>;
  delete(id: string): Promise<boolean>;
  findById(id: string): Promise<T | null>;
}

// 2. Implement the Generic Abstract Class
export abstract class BaseRepository<T extends Document> implements IBaseRepository<T> {
  // 'protected' allows classes extending this to access the raw Mongoose model if needed
  protected readonly model: Model<T>;

  constructor(model: Model<T>) {
    this.model = model;
  }

  async create(item: Partial<T>): Promise<T> {
    return await this.model.create(item);
  }

  async update(id: string, item: Partial<T>): Promise<T | null> {
    // { new: true } tells Mongoose to return the modified document rather than the old one
    return await this.model.findByIdAndUpdate(id, item as UpdateQuery<T>, { new: true }).exec();
  }

  async delete(id: string): Promise<boolean> {
    const result = await this.model.findByIdAndDelete(id).exec();
    return result !== null;
  }

  async findById(id: string): Promise<T | null> {
    return await this.model.findById(id).exec();
  }
}

```
## chapter -3 advanced crud

# why we do this
```
in a beginner app, CRUD (Create, Read, Update, Delete) is as simple as passing data straight to the database and returning the result.

In an enterprise app, raw database operations are dangerous. If you try to create a user with an email that already exists, Mongoose or PostgreSQL will throw a massive, ugly stack trace (like MongoServerError: E11000 duplicate key error). If you let that raw error leak out to your Controller, your app might crash, or you might expose sensitive database information to the user.

```
# what happens with super
```
if a class extends another class and you define a constructor, TypeScript and JavaScript strictly enforce that you must call super().

If you try to write this:

TypeScript
export class DuplicateError extends Error { 
  constructor(msg: string) { 
    // We forgot to call super(msg)!
    console.log("Error created"); 
  } 
}
The Output: Your code will immediately throw a compilation error and refuse to build.

ReferenceError: Must call super constructor in derived class before accessing 'this' or returning from derived constructor

JavaScript physically blocks you from creating the error. The parent class (Error) is the foundation of the house. JavaScript refuses to let you build the roof (your custom DuplicateError) until the foundation (super()) is poured.
```
## implementation

```
package repository

import (
	"context"
	"errors"
	"strings"
	"gorm.io/gorm"
)

// Custom Domain Errors
var (
	ErrNotFound      = errors.New("record not found")
	ErrDuplicateData = errors.New("duplicate data constraint violation")
)

type baseRepository[T any] struct {
	db *gorm.DB
}

func NewBaseRepository[T any](db *gorm.DB) *baseRepository[T] {
	return &baseRepository[T]{db: db}
}

// --- C: CREATE ---
func (r *baseRepository[T]) Create(ctx context.Context, entity *T) error {
	err := r.db.WithContext(ctx).Create(entity).Error
	if err != nil {
		// Catch Postgres/MySQL duplicate key errors (Implementation varies slightly by driver)
		if strings.Contains(err.Error(), "Duplicate entry") || strings.Contains(err.Error(), "unique constraint") {
			return ErrDuplicateData
		}
		return err
	}
	return nil
}

// --- R: READ ---
func (r *baseRepository[T]) FindByID(ctx context.Context, id uint) (*T, error) {
	var entity T
	err := r.db.WithContext(ctx).First(&entity, id).Error
	if err != nil {
		// Translate GORM's internal not found error to our Clean Domain error
		if errors.Is(err, gorm.ErrRecordNotFound) {
			return nil, ErrNotFound
		}
		return nil, err
	}
	return &entity, nil
}

// --- U: UPDATE ---
func (r *baseRepository[T]) Update(ctx context.Context, id uint, entity *T) error {
    // In GORM, updating with a struct only updates non-zero fields (Partial Update)
	result := r.db.WithContext(ctx).Model(entity).Where("id = ?", id).Updates(entity)
	
	if result.Error != nil {
		return result.Error
	}
	if result.RowsAffected == 0 {
		return ErrNotFound
	}
	
	return nil
}

import { Model, Document, UpdateQuery } from 'mongoose';

// Custom Domain Errors (Your app understands these)
export class NotFoundError extends Error { constructor(msg: string) { super(msg); } }
export class DuplicateError extends Error { constructor(msg: string) { super(msg); } }

export abstract class BaseRepository<T extends Document> {
  protected readonly model: Model<T>;

  constructor(model: Model<T>) {
    this.model = model;
  }

  // --- C: CREATE ---
  async create(item: Partial<T>): Promise<T> {
    try {
      return await this.model.create(item);
    } catch (error: any) {
      // Catch MongoDB Duplicate Key Error (Code 11000)
      if (error.code === 11000) {
        throw new DuplicateError(`A record with this data already exists.`);
      }
      throw error; // Rethrow if it's a different error
    }
  }

  // --- R: READ ---
  async findById(id: string): Promise<T> {
    const record = await this.model.findById(id).exec();
    
    // Do not return null. Throw a predictable error if not found.
    if (!record) {
      throw new NotFoundError(`Record with ID ${id} not found.`);
    }
    
    return record;
  }

  // --- U: UPDATE ---
  async update(id: string, item: Partial<T>): Promise<T> {
    // { new: true } ensures we get the UPDATED document back, not the old one
    // { runValidators: true } ensures Mongoose schema rules are enforced on updates
    const updatedRecord = await this.model
      .findByIdAndUpdate(id, item as UpdateQuery<T>, { new: true, runValidators: true })
      .exec();

    if (!updatedRecord) {
      throw new NotFoundError(`Cannot update. Record with ID ${id} not found.`);
    }

    return updatedRecord;
  }

  // --- D: DELETE ---
  async delete(id: string): Promise<boolean> {
    const result = await this.model.findByIdAndDelete(id).exec();
    if (!result) {
        throw new NotFoundError(`Cannot delete. Record with ID ${id} not found.`);
    }
    return true;
  }
}

```
## the dynamic query builder
```
export class ProductRepository extends BaseRepository<ProductDocument> {
  
  // 2. The Dynamic Query Builder Method
  async findByFilters(filters: ProductFilters): Promise<ProductDocument[]> {
    // Start with an empty query object
    const query: FilterQuery<ProductDocument> = {};

    // Dynamically attach conditions only if they exist in the request
    if (filters.status) {
      query.status = filters.status;
    }

    if (filters.category) {
      query.category = filters.category;
    }

    // Handle range queries dynamically
    if (filters.minPrice || filters.maxPrice) {
      query.price = {};
      if (filters.minPrice) query.price.$gte = filters.minPrice;
      if (filters.maxPrice) query.price.$lte = filters.maxPrice;
    }

    // Handle text search dynamically using Regex (or $text index)
    if (filters.search) {
      query.$or = [
        { name: { $regex: filters.search, $options: 'i' } }, // Case-insensitive search
        { description: { $regex: filters.search, $options: 'i' } }
      ];
    }

    // Execute the dynamically built query!
    return await this.model.find(query).exec();
  }
}

Part 1: Handling the Price Range
JavaScript
if (filters.minPrice || filters.maxPrice) {
  query.price = {};
  if (filters.minPrice) query.price.$gte = filters.minPrice;
  if (filters.maxPrice) query.price.$lte = filters.maxPrice;
}
The Logic
This section checks if the user has requested to filter items by price. A user might want items above a certain price, below a certain price, or strictly between two prices. The code dynamically builds the query so it only applies the constraints the user actually provided.

The Syntax
if (filters.minPrice || filters.maxPrice): The || (Logical OR) means: "If the user provided a minimum price OR a maximum price, execute the code block."

query.price = {};: Before we can attach minimum or maximum conditions, we have to tell JavaScript that query.price is an object. If we didn't do this, trying to add properties to it would throw an error.

$gte and $lte: These are reserved MongoDB query operators.

$gte stands for Greater Than or Equal to.

$lte stands for Less Than or Equal to.

Dynamic Assignment:

If filters.minPrice is 50, the query becomes { price: { $gte: 50 } }.

If filters.maxPrice is 100, it adds to the object, making it { price: { $gte: 50, $lte: 100 } }.


Part 2: Handling the Text Search
JavaScript
if (filters.search) {
  query.$or = [
    { name: { $regex: filters.search, $options: 'i' } }, 
    { description: { $regex: filters.search, $options: 'i' } }
  ];
}

The Logic
This section checks if the user typed something into a search bar (represented by filters.search). If they did, it tells the database: "Find me any document where the search term shows up in the 'name' of the product, OR in the 'description' of the product." #### The Syntax

if (filters.search): Checks if a search string exists. If it's empty or undefined, it skips this part entirely.

$or: This is a MongoDB logical operator. It takes an array [] of conditions and will return documents that match at least one of the conditions inside the array.

$regex: This stands for Regular Expression. Instead of looking for an exact, identical match (like "Apple" === "Apple"), $regex allows for partial matches. If the search term is "app", it will find "Apple", "Snapple", and "application".

$options: 'i': The 'i' flag stands for case-insensitive. This ensures that if the user searches for "iphone", the database will still return results for "iPhone" or "IPHONE".

package repository

import (
	"context"
	"gorm.io/gorm"
)

// 1. Define the filter struct
type ProductFilters struct {
	Search   *string // Using pointers so we can check if they are nil (not provided)
	Category *string
	MinPrice *float64
	MaxPrice *float64
	Status   *string
}

type ProductRepository struct {
	*baseRepository[Product]
}

// 2. The Dynamic Builder Method
func (r *ProductRepository) FindByFilters(ctx context.Context, filters ProductFilters) ([]*Product, error) {
	var products []*Product
	
    // Start with the base query connection
	query := r.db.WithContext(ctx).Model(&Product{})

    // Dynamically chain conditions
	if filters.Status != nil {
		query = query.Where("status = ?", *filters.Status)
	}

	if filters.Category != nil {
		query = query.Where("category = ?", *filters.Category)
	}

	if filters.MinPrice != nil {
		query = query.Where("price >= ?", *filters.MinPrice)
	}

	if filters.MaxPrice != nil {
		query = query.Where("price <= ?", *filters.MaxPrice)
	}

	if filters.Search != nil {
        // Build a SQL ILIKE/LIKE search dynamically
		searchTerm := "%" + *filters.Search + "%"
		query = query.Where("name ILIKE ? OR description ILIKE ?", searchTerm, searchTerm)
	}

    // Finally, execute the heavily chained query
	err := query.Find(&products).Error
	return products, err
}

```

# Chapter-5 ## Pagination

## why we do this

```
Chapter 5: Pagination (Offset-Based)
When your database has 10 records, .find() works perfectly. When your database has 10 million records, .find() will consume all your server's RAM and crash the application instantly.

Pagination is the process of fetching data in small, manageable chunks. The most common enterprise implementation is Offset-Based Pagination, which relies on two mathematical concepts:

Limit: How many items to grab (e.g., 10 per page).

Skip (Offset): How many items to skip before grabbing the next batch. (e.g., If you are on Page 3 with a limit of 10, you skip the first 20 items).

Let's integrate a robust, reusable paginated response into our generic architecture.

The Goal: The Paginated Wrapper
When a frontend developer requests a page of data, they don't just need the array of products. They need metadata to render their "Next Page" and "Previous Page" buttons.

Every paginated response in your API should look exactly like this:

JSON
{
  "data": [{ "id": 1, "name": "Product A" }, { "id": 2, "name": "Product B" }],
  "meta": {
    "totalRecords": 150,
    "currentPage": 1,
    "totalPages": 15,
    "limit": 10,
    "hasNext": true,
    "hasPrev": false
  }
}
```
## implementation

```
import { Model, Document, FilterQuery } from 'mongoose';

// 1. The standard output contract
export interface PaginatedResult<T> {
  data: T[];
  meta: {
    totalRecords: number;
    currentPage: number;
    totalPages: number;
    limit: number;
    hasNext: boolean;
    hasPrev: boolean;
  };
}

export abstract class BaseRepository<T extends Document> {
  protected readonly model: Model<T>;
  
  constructor(model: Model<T>) {
    this.model = model;
  }

  // 2. The Paginated Method
  async findPaginated(
    filter: FilterQuery<T> = {}, 
    page: number = 1, 
    limit: number = 10
  ): Promise<PaginatedResult<T>> {
    
    // Calculate the Skip value
    const skip = (page - 1) * limit;

    // Run both queries concurrently for performance
    const [data, totalRecords] = await Promise.all([
      this.model.find(filter).skip(skip).limit(limit).exec(),
      this.model.countDocuments(filter).exec()
    ]);

    // Calculate metadata
    const totalPages = Math.ceil(totalRecords / limit);

    return {
      data,
      meta: {
        totalRecords,
        currentPage: page,
        totalPages,
        limit,
        hasNext: page < totalPages,
        hasPrev: page > 1
      }
    };
  }
}

// Inside your Controller
const page = parseInt(req.query.page as string) || 1;
const limit = parseInt(req.query.limit as string) || 10;

// The repository handles the math and formatting automatically
const result = await this.productRepo.findPaginated({ status: 'active' }, page, limit);
res.json(result);

// Inside your Controller
const page = parseInt(req.query.page as string) || 1;
const limit = parseInt(req.query.limit as string) || 10;

// The repository handles the math and formatting automatically
const result = await this.productRepo.findPaginated({ status: 'active' }, page, limit);
res.json(result);

2. How does searching and skipping pages work automatically?
The backend does not magically know what page the user is on. The backend is "stateless." Every time a user clicks "Next Page," the frontend makes a brand new HTTP request, and the backend does the math from scratch.

Let's trace a real scenario.

A user searches for "Product X".

There are 35 total "Product X" items in your database.

Your API is set to a limit of 10 items per page.

Here is how the backend calculates the exact slice of data to fetch using the golden formula: Skip = (Page - 1) * Limit

Step 1: The First Page
The frontend requests: GET /products?search=Product X&page=1

Node gets page = 1 and limit = 10.

The Math: Skip = (1 - 1) * 10 = 0

Database Action: MongoDB finds all 35 items, skips 0, and grabs the first 10.

Returns: Items 1 to 10.



```

## chapter-6 (cursor pagination)

```
problem:
At the end of Chapter 5, we identified the fatal flaw of offset pagination: The "Skip" penalty. If a user goes to Page 10,000, the database has to physically scan and discard 100,000 rows just to find the next 10. Furthermore, if a new product is inserted while the user is browsing, the entire dataset shifts, and the user might see the exact same product on Page 2 that they just saw on Page 1.
The Concept: The Bookmark
Instead of doing math (Skip = Page * Limit), Cursor Pagination acts like a bookmark.

You tell the database: "I don't care what page I am on. Here is the ID of the last item I looked at. Just give me the next 10 items that come immediately after this ID."

Because database IDs (like MongoDB's _id or SQL's Primary Key id) are indexed and sequential, the database can instantly jump to that exact spot without scanning anything else.


```
![alt text](image-6.png)
## implementation
```
1. The TypeScript / Node.js Implementation (Mongoose)
In MongoDB, _id contains a timestamp. Because it is naturally sortable, it is the perfect cursor.

We will implement a neat trick: we ask the database for limit + 1. If we want 10 items, we ask for 11. If the database returns 11 items, we instantly know there is a "Next Page", and we simply pop the 11th item off before sending the data to the user!

import { Model, Document, FilterQuery } from 'mongoose';

// 1. The output contract
export interface CursorPaginatedResult<T> {
  data: T[];
  meta: {
    nextCursor: string | null;
    hasNext: boolean;
  };
}

export abstract class BaseRepository<T extends Document> {
  protected readonly model: Model<T>;

  constructor(model: Model<T>) {
    this.model = model;
  }

  // 2. The Cursor Paginated Method
  async findCursorPaginated(
    filter: FilterQuery<T> = {},
    cursor: string | null = null,
    limit: number = 10
  ): Promise<CursorPaginatedResult<T>> {
    
    // Copy the filter so we don't mutate the original request
    const query = { ...filter };

    // If the user provided a cursor, we append the $gt (Greater Than) rule
    if (cursor) {
      query._id = { $gt: cursor }; 
    }

    // Notice we fetch 'limit + 1' to check if more data exists
    const data = await this.model.find(query).limit(limit + 1).exec();

    // Check if we got that extra item
    const hasNext = data.length > limit;
    
    if (hasNext) {
      data.pop(); // Remove the 11th item, keep it strictly to the limit
    }

    // The new cursor is simply the _id of the last item in our array
    const nextCursor = hasNext ? data[data.length - 1]._id.toString() : null;

    return {
      data,
      meta: {
        nextCursor,
        hasNext
      }
    };
  }
}
How the Frontend uses it:

Initial Request: GET /products?limit=10

Backend returns Data + nextCursor: "64a7b..."

Next Request: GET /products?limit=10&cursor=64a7b...


in golang
Go Generics introduce a unique challenge here. The [T any] generic doesn't know that your struct has an ID field.

To solve this the "Go Way," we create a tiny interface called Identifiable. Any struct that wants to use Cursor Pagination must have a method to return its ID.

package repository

import (
	"context"
	"gorm.io/gorm"
)

// 1. The Interface Constraint (Forces the struct to have a GetID method)
type Identifiable interface {
	GetID() uint
}

// 2. The output contract
type CursorPaginatedResult[T any] struct {
	Data       []T  `json:"data"`
	NextCursor uint `json:"next_cursor,omitempty"`
	HasNext    bool `json:"has_next"`
}

type baseRepository[T Identifiable] struct {
	db *gorm.DB
}

// 3. The Method
func (r *baseRepository[T]) FindCursorPaginated(ctx context.Context, cursor uint, limit int, scopes ...func(*gorm.DB) *gorm.DB) (*CursorPaginatedResult[T], error) {
	var data []T

	query := r.db.WithContext(ctx).Model(new(T))
	
    // Apply dynamic filters (from Chapter 4)
	for _, scope := range scopes {
		query = scope(query)
	}

	// The Core Cursor Logic: Get everything AFTER the bookmark
	if cursor > 0 {
		query = query.Where("id > ?", cursor)
	}

	// Fetch limit + 1
	err := query.Order("id ASC").Limit(limit + 1).Find(&data).Error
	if err != nil {
		return nil, err
	}

	hasNext := len(data) > limit
	var nextCursor uint

	if hasNext {
		// Slice off the extra item
		data = data[:limit] 
		
        // Use the interface to grab the ID of the last item
		lastItem := data[len(data)-1]
		nextCursor = lastItem.GetID() 
	}

	return &CursorPaginatedResult[T]{
		Data:       data,
		NextCursor: nextCursor,
		HasNext:    hasNext,
	}, nil
}





```
## benefit
```
Part 1: How limit(limit + 1) works
JavaScript
const data = await this.model.find(query).limit(limit + 1).exec();
This is a clever trick to figure out if there is a "Next Page" without having to run a second, expensive database query to count the total number of documents.

The Logic:
Let's say the user wants to see 10 items per page (limit = 10).

Instead of asking the database for 10 items, your code asks for 11 (10 + 1).

If the database returns 11 items: You know for a fact that there are more items waiting on the next page. You take the first 10 to send to the user, and use the presence of that 11th item to tell the frontend "Hey, there is a next page."

If the database returns 10 or fewer items: You know you have hit the absolute end of the list. There is no next page.

What if the user needs to start somewhere specific?
If you don't want to start at the absolute beginning of the database, you usually don't use an _id as your initial cursor. Instead, you use a Date or Timestamp.

For example, if you are building an event log and want the initial load to start from exactly 24 hours ago:

The frontend calculates the timestamp for 24 hours ago: 1689000000000.

The frontend sends that as the starting point: GET /api/events?limit=10&startDate=1689000000000.

The backend uses that date for the first query: query.createdAt = { $gt: startDate }.

From that point on, the backend sends back standard _id cursors for the subsequent pages.

When using timestamps for cursor pagination, there is a hidden trap: What happens if two documents are created at the exact same millisecond?

If they share the exact same timestamp, and one ends up on Page 1 while the other gets pushed to Page 2, your $gt: cursor logic might accidentally skip the second item entirely.

To fix this, developers almost always use a Compound Index for cursor pagination. You sort by the timestamp first, and use the unique _id as a fallback tie-breaker.

The Compound Index:

JavaScript
// Index by createdAt first, then by _id to guarantee a strict, unique order
eventSchema.index({ createdAt: -1, _id: -1 }); 
The Query:

JavaScript
// The frontend now sends BOTH the last timestamp and the last _id
if (cursorTimestamp && cursorId) {
  query.$or = [
    { createdAt: { $lt: cursorTimestamp } }, // Older items
    { 
      createdAt: cursorTimestamp, 
      _id: { $lt: cursorId } // Tie-breaker for items with the exact same timestamp
    }
  ];
}


```

## chapter-7 (transactions)
```
1. The TypeScript / Node.js Implementation (Mongoose)
In Mongoose, a transaction state is held inside a ClientSession. We need to update our BaseRepository so every method can optionally accept a session.

Step 1: Update the Base Repository
Notice the options?: { session?: ClientSession } parameter. We quietly added this back in Chapter 3, and this is why!

TypeScript
import { Model, Document, ClientSession } from 'mongoose';

export abstract class BaseRepository<T extends Document> {
  protected readonly model: Model<T>;
  constructor(model: Model<T>) { this.model = model; }

  // Pass the session down to Mongoose
  async create(item: Partial<T>, options?: { session?: ClientSession }): Promise<T> {
    const docs = await this.model.create([item], { session: options?.session });
    return docs[0];
  }

  async update(id: string, item: Partial<T>, options?: { session?: ClientSession }): Promise<T | null> {
    return await this.model
      .findByIdAndUpdate(id, item, { new: true, session: options?.session })
      .exec();
  }
}
Step 2: The Service Layer (Orchestrating the Transaction)
Now, the Service layer starts the session and hands it to the repositories.

TypeScript
import mongoose from 'mongoose';

class CheckoutService {
  constructor(
    private orderRepo: OrderRepository,
    private inventoryRepo: InventoryRepository
  ) {}

  async processCheckout(userId: string, cartItems: any[]) {
    // 1. Start the Session
    const session = await mongoose.startSession();
    
    // 2. Start the Transaction
    session.startTransaction();

    try {
      // 3. Execute all operations, passing the session to the repositories
      const order = await this.orderRepo.create({ userId, status: 'paid' }, { session });
      
      for (const item of cartItems) {
         await this.inventoryRepo.deductStock(item.productId, item.qty, { session });
      }

      // 4. If we reach here without errors, COMMIT!
      await session.commitTransaction();
      return order;

    } catch (error) {
      // 5. If ANY error is thrown, ROLLBACK!
      await session.abortTransaction();
      throw error; 
    } finally {
      // 6. Always clean up
      session.endSession();
    }
  }
}

Go and GORM handle this beautifully. In GORM, a transaction creates a special, cloned database connection pointer (tx *gorm.DB).

To make this work with our Repository pattern, we need a way to tell our repository: "Hey, stop using the global database connection, and use this temporary Transaction connection instead."

Step 1: Add a WithTx method to the Base Repository
Go
package repository

import (
	"context"
	"gorm.io/gorm"
)

type Repository[T any] interface {
	Create(ctx context.Context, entity *T) error
	Update(ctx context.Context, id uint, entity *T) error
    // New: A method to clone the repo with a transaction DB
	WithTx(tx *gorm.DB) Repository[T] 
}

type baseRepository[T any] struct {
	db *gorm.DB // This could be the global DB, OR a Transaction DB
}

func NewBaseRepository[T any](db *gorm.DB) Repository[T] {
	return &baseRepository[T]{db: db}
}

// WithTx returns a new instance of the repository, but uses the transaction pointer
func (r *baseRepository[T]) WithTx(tx *gorm.DB) Repository[T] {
	return &baseRepository[T]{db: tx}
}

func (r *baseRepository[T]) Create(ctx context.Context, entity *T) error {
	return r.db.WithContext(ctx).Create(entity).Error // Uses whatever 'r.db' currently is
}
Step 2: The Service Layer (Orchestrating the Transaction)
GORM has an awesome db.Transaction() wrapper that automatically handles committing if the function returns nil, and rolling back if it returns an error.

Go
package service

import (
	"context"
	"gorm.io/gorm"
)

type CheckoutService struct {
	db            *gorm.DB // Needs the raw DB to start the transaction
	orderRepo     repository.OrderRepository
	inventoryRepo repository.InventoryRepository
}

func (s *CheckoutService) ProcessCheckout(ctx context.Context, userID uint, items []CartItem) error {
	
    // Start the automatic Transaction block
	err := s.db.Transaction(func(tx *gorm.DB) error {
		
		// 1. Bind our repositories to this specific transaction
		txOrderRepo := s.orderRepo.WithTx(tx)
		txInventoryRepo := s.inventoryRepo.WithTx(tx)

		// 2. Execute business logic using the Transaction-bound repositories
		order := &Order{UserID: userID, Status: "paid"}
		if err := txOrderRepo.Create(ctx, order); err != nil {
			return err // Returning an error instantly ROLLS BACK everything
		}

		for _, item := range items {
			if err := txInventoryRepo.DeductStock(ctx, item.ProductID, item.Qty); err != nil {
				return err // ROLLS BACK the order creation too!
			}
		}

		// 3. Returning nil instantly COMMITS everything
		return nil
	})

	return err
}





```
## chapter-8 bulk operations
```
Welcome to Chapter 8. Up until now, our repository has been optimized for handling single actions (one user checking out, one product being updated).

But what happens when your company acquires a competitor and you need to import 50,000 new products into your database via a CSV file?

The Problem: The "Death by a Thousand Queries"
If a junior developer is asked to import 50,000 products, they will usually write code that looks like this:

TypeScript
// ❌ The Application Killer
for (const product of massiveArray) {
    await productRepository.create(product); 
}
This is catastrophic. You are opening 50,000 separate network requests to your database.

Network Latency: If one round-trip to the DB takes 10ms, this loop will take 500 seconds (over 8 minutes) to finish.

Connection Pool Exhaustion: Your database will run out of available connections, blocking real users from using your app.

RAM Spikes: The application will likely crash with an "Out of Memory" error before it even finishes.




```
## implementation
```
Instead of sending 50,000 tiny boxes in 50,000 separate cars, we pack all 50,000 boxes into a single massive cargo ship. Bulk operations execute thousands of database commands in a single network round-trip.

Let's add these heavy-duty tools to our BaseRepository.

1. The TypeScript / Node.js Implementation (Mongoose)
Mongoose provides two amazing tools for this:

insertMany: Highly optimized for just creating data.

bulkWrite: The "Swiss Army Knife." It allows you to mix and match Inserts, Updates, and Deletes in a single array and send them all at once!

TypeScript
import { Model, Document, ClientSession, AnyBulkWriteOperation } from 'mongoose';

export abstract class BaseRepository<T extends Document> {
  protected readonly model: Model<T>;

  constructor(model: Model<T>) {
    this.model = model;
  }

  // 1. Bulk Insert (For importing massive amounts of new data)
  async insertMany(items: Partial<T>[], options?: { session?: ClientSession }): Promise<T[]> {
    // Mongoose handles chunking this under the hood for MongoDB
    const docs = await this.model.insertMany(items, { session: options?.session });
    return docs as unknown as T[];
  }

  // 2. Bulk Write (For complex syncs: e.g., Update this, Delete that, Insert these)
  async bulkWrite(
    operations: AnyBulkWriteOperation<T>[], 
    options?: { session?: ClientSession }
  ): Promise<any> {
    // Sends a mixed array of instructions to the database in ONE network call
    const result = await this.model.bulkWrite(operations, { session: options?.session });
    return result;
  }
}
How the Service Layer uses bulkWrite:
Imagine an inventory sync script that runs every night:

TypeScript
const operations = [
  { updateOne: { filter: { sku: 'A1' }, update: { stock: 50 } } }, // Update
  { insertOne: { document: { sku: 'B2', stock: 100 } } },          // Insert
  { deleteOne: { filter: { sku: 'C3' } } }                         // Delete
];

// 3 operations, but only ONE network request!
await productRepo.bulkWrite(operations);


golang
In Golang, dealing with SQL databases (like Postgres or MySQL) introduces a physical limitation: SQL databases have a maximum number of parameters they can accept in a single query (e.g., Postgres limits you to 65,535 parameters).

If you try to insert 100,000 records at once, the SQL query string gets too large and crashes the database.

Therefore, in Go, we use Batching (Chunking). We tell GORM to take our slice of 100,000 items and automatically break it down into safe chunks (e.g., 1,000 items at a time).

package repository

import (
	"context"
	"gorm.io/gorm"
)

type Repository[T any] interface {
	// ... previous CRUD methods
	CreateInBatches(ctx context.Context, entities []*T, batchSize int) error
}

type baseRepository[T any] struct {
	db *gorm.DB
}

// Bulk Insert with safe chunking
func (r *baseRepository[T]) CreateInBatches(ctx context.Context, entities []*T, batchSize int) error {
	// If batchSize is 0, default to a safe number like 1000
	if batchSize <= 0 {
		batchSize = 1000
	}

	// GORM automatically splits the 'entities' slice into chunks of 'batchSize'
	// and executes a single INSERT query for each chunk.
	return r.db.WithContext(ctx).CreateInBatches(entities, batchSize).Error
}
// Create a slice of 50,000 users
var massiveUserList []*User = loadUsersFromCSV() 

// Insert them 2,000 at a time. 
// Total queries: 25. Total time: A few milliseconds.
err := userRepo.CreateInBatches(ctx, massiveUserList, 2000)
⚠️ The Danger of Bulk Operations (The Trade-offs)
Before you use Bulk Operations, you must understand what you are sacrificing for speed:

Bypassing Validation Hooks: In many ORMs (including Mongoose), using insertMany or bulkWrite often bypasses the pre('save') hooks in your models. If you have logic that automatically hashes a user's password before saving, a bulk insert might save the raw, unhashed password to the database!

All-or-Nothing Failures: If you are inserting 10,000 records and record #9,999 has a duplicate email, the entire batch might fail. You must configure your bulk operations to either abort the whole batch, or ignore errors and insert the valid ones (in MongoDB, this is called ordered: false).

With performance dialed in, we need to talk about data retention. Deleting data is permanent, and in the enterprise world, you never actually delete anything.

How to Fix It
If you need to do bulk operations but still need your password-hashing logic to execute, you have two primary options:

Option 1: Map and Promise.all (Best for small/medium sets)
Instead of a bulk database tool, loop through the records manually to create Mongoose documents, allowing the hooks to fire.

JavaScript
const usersToImport = [/* ... raw users ... */];

const savePromises = usersToImport.map(async (userData) => {
  const user = new User(userData);
  return user.save(); // This triggers the pre('save') hook!
});

await Promise.all(savePromises);
Option 2: Pre-hash the data yourself (Best for huge data sets)
If you have millions of records and must use insertMany for performance, you have to manually handle the encryption layer before passing the data to the method.

JavaScript
const rawUsers = [/* ... raw users ... */];

// Manually hash the passwords in code first
const hashedUsers = await Promise.all(
  rawUsers.map(async (user) => ({
    ...user,
    password: await bcrypt.hash(user.password, 10)
  }))
);

// Now it's safe to use bulk operations
await User.insertMany(hashedUsers);

```
## softdelete

```
Instead of wiping the row or document from the disk, we simply add two columns or fields to our data structure:

isDeleted (a boolean flag: true/false)

deletedAt (a timestamp indicating exactly when it happened)

When a resource is "deleted," we update isDeleted to true. Then, whenever we query the database for active resources, we automatically filter out anything where isDeleted is true.


```
## implementation

```
import { Model, Document, FilterQuery, UpdateQuery } from 'mongoose';

// 1. Define a base interface that all Soft-Deletable Mongoose schemas must implement
export interface ISoftDeletable extends Document {
  isDeleted: boolean;
  deletedAt: Date | null;
}

export abstract class BaseRepository<T extends ISoftDeletable> {
  protected readonly model: Model<T>;

  constructor(model: Model<T>) {
    this.model = model;
  }

  // --- THE SOFT DELETE ACTION ---
  async softDelete(id: string): Promise<boolean> {
    const result = await this.model.findByIdAndUpdate(
      id,
      {
        $set: { isDeleted: true, deletedAt: new Date() }
      } as unknown as UpdateQuery<T>
    ).exec();

    return result !== null;
  }

  // --- THE RESTORE ACTION ---
  async restore(id: string): Promise<boolean> {
    const result = await this.model.findByIdAndUpdate(
      id,
      {
        $set: { isDeleted: false, deletedAt: null }
      } as unknown as UpdateQuery<T>
    ).exec();

    return result !== null;
  }

  // --- UPGRADED QUERIES (Automatically filter out deleted items) ---
  
  async findById(id: string): Promise<T | null> {
    // Only return the item if it hasn't been soft-deleted
    return await this.model.findOne({ _id: id, isDeleted: false } as FilterQuery<T>).exec();
  }

  async find(filter: FilterQuery<T> = {}): Promise<T[]> {
    // Merge the user's filter with the safe soft-delete filter
    const safeFilter = { ...filter, isDeleted: false };
    return await this.model.find(safeFilter as FilterQuery<T>).exec();
  }
}

package repository

import (
	"context"
	"gorm.io/gorm"
)

// GORM provides this automatically, but this is what your model looks like:
type Product struct {
	gorm.Model          // Contains ID, CreatedAt, UpdatedAt, and DeletedAt
	Name       string
	Price      float64
}

type baseRepository[T any] struct {
	db *gorm.DB
}

// --- THE SOFT DELETE ACTION ---
func (r *baseRepository[T]) SoftDelete(ctx context.Context, id uint) error {
	var entity T
	
	// Because T embeds gorm.Model (which has a DeletedAt field), 
	// GORM will automatically run an UPDATE query setting deleted_at to the current time,
	// instead of executing a raw SQL DELETE.
	return r.db.WithContext(ctx).Where("id = ?", id).Delete(&entity).Error
}

// --- THE RESTORE ACTION (Un-deleting in GORM) ---
func (r *baseRepository[T]) Restore(ctx context.Context, id uint) error {
	var entity T
	
	// 'Unscoped' tells GORM to temporarily bypass the hidden soft-delete filter
	// so we can find the deleted record and clear the timestamp.
	return r.db.WithContext(ctx).Unscoped().Model(&entity).Where("id = ?", id).Update("deleted_at", nil).Error
}

// --- QUERYING DELETED RECORDS ---
func (r *baseRepository[T]) FindAllIncludingDeleted(ctx context.Context) ([]*T, error) {
	var entities []*T
	
	// Use Unscoped() if you have an admin dashboard that explicitly needs to show deleted items
	err := r.db.WithContext(ctx).Unscoped().Find(&entities).Error
	return entities, err
}
While Soft Delete is crucial for production, it introduces two massive architectural bugs you must watch out for:

The Unique Key Dilemma: Imagine your User table has a unique database constraint on the email column. If a user with the email bob@example.com soft-deletes their account, the row is still physically there. If a new user tries to sign up as bob@example.com, the database will throw a Unique Constraint Conflict Error!

The Fix: In SQL databases, developers often create a composite unique index combining the email and the deleted_at column. Since deleted_at is unique (a specific timestamp), you can have multiple deleted bobs, but only one active bob.

Cascading Soft Deletes: If you soft-delete a Store, what happens to all the Products belonging to that store? If you leave them active, they might still show up in global searches. Your repository or service layer must orchestrate a cascading update to soft-delete "gitu" children"new-dada" records ## new-feature-2 when a parent is soft-deleted.

```

