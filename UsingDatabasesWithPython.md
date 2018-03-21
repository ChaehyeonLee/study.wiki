# Object Oriented Python

```html
Class - a template
Attribute – A variable within a class
Method - A function within a class
Object - A particular instance of a class
Constructor – Code that runs when an object is created
Inheritance - The ability to extend a class to make a new class
```
dir()함수는 그 object가 가지고 있는 method들과 attribute들을 나열한다.

# Basic Structured Query Language

## 1. Relational Databases

Relational databases model data by storing rows and columns in tables.
```html
Database - contains many tables
Relation (or table) - contains tuples and attributes
Tuple (or row) - a set of fields that generally represents an “object” like a person or a music track
Attribute (also column or field) - one of possibly many elements of data corresponding to the object represented by the row
```

![img1](https://github.com/ChaehyeonLee/study/blob/master/github_wiki_imgs/UDWP_img1.PNG)

데이터베이스는 lots of complexity를 가지고 있다. 이전에는 우리가 코드를 작성하면 이 complexity에 직접 이야기를 해야했지만, 그 사이에 database application을 만들고, 그 database application에 이야기를 하는 방식으로 좀 더 쉽게 원하는 작업을 할 수 있게되었다. (because the complexity could all be hidden in database application)<br>
<br>
SQL은 잘 정돈된 데이터들에 대해서 코드를 작성하기에 아주 좋은 방법이고, python은 unstructured rough data를 handle하는데 있어서 좋은 방법이다. 따라서, Python+SQL은 아주 powerful하다.(Python cleans up the data. SQL is a great way to store and retrieve data.) <br>
SQL은 4개의 basic fuctions가 있는데, Create, Read, Update, Delete(CRUD라고 부름)가 그 4개 이다. <br>
<br>

# Data Models and Relational SQL
```html
Primary key - generally an integer auto-increment field
Logical key - What the outside world uses for lookup
Foreign key - generally an integer key pointing to a row in another table
              foreign key는 그 table이 다른 table의 primary key를 가리키는 key를 포함하는 column을 가질 때 사용한다.
              모든 primary key들이 integer일 때, 모든 foreign key들은 integer이다.(this is good - very good)
```
Key Rules: <br>
1. logical key를 primary key로 사용하지 말것
2. Logical keys can and do change, albeit slowly
3. Relationships that are based on matching string fields are less efficient than integers

## 1. Reconstructing Data with JOIN
Databases에서는 "you reconstruct any replication, but you don't actually store the replication."<br>
<br>
JOIN은 select 연산의 일부로 하나 이상의 테이블을 연결한다. <br>
예로는, select Album.title, Artist.name from Album join Artist on Album.artist_id = Artist.id <br>
만약 ON clause가 없이 JOIN을 사용하게 되면, all possible combinations of rows를 얻게 된다.<br>
예를 들어, 4 rows를 가진 table과 8 rows를 가진 table을 ON clause 없이 JOIN하게 되면 총 32(4x8) rows를 보여준다. <br>
즉 match하지 않는 엉뚱한 값들도 연결하여 보여준다.<br>
<br>

## 2. Many-to-Many Relationships
Many-to-Many Relationship을 모델링할 때, 우리는 두 테이블 사이에 Junction Table이라는 connection을 위한 table을 추가해야한다.<br>
Junction Table은 foreign keys로 이루어져 있고, 보통 separate primary key가 존재하지는 않는다. 연결할 tables의 primary keys의 combination을 primary key로 사용한다.<br>
가끔 junction table에 조금의 추가 data를 넣기도 하는데, 이는 그 링크 자체의 role등 추가적인 정보를 나타내기 위한것이다.<br>
connection을 위한 table을 추가함으로써, 우리는 many-to-many relationship을 두 개의 many-to-one relationship으로 분리할 수 있게된다.<br>
 