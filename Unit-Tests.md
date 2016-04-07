Our unit tests were done with the Python's unittest framework and Coverage3. The unit tests in tests.py test the correctness of our models. We used three different types of tests to test each of the models we created.  

The first method was to query by id and check to see if the result of the query had id equal to the id requested.  
```python
def test_model_author_1(self):
    with app.app_context():
        testauthor = Author.query.get(1)
        self.assertEqual(testauthor.id, 1)
```

The second method was to query by an attribute in the table and check to see if the attribute of the result of the query was equal to what was requested.  

```python
def test_model_author_2(self):
    with app.app_context():
        testauthor = Author.query.filter_by(
            first_name='Anthony', last_name='Doerr')
        self.assertEqual(testauthor[0].first_name, 'Anthony')
        self.assertEqual(testauthor[0].last_name, 'Doerr')
```

The third method was to query by an attribute in the table and check to see if another attribute of the result of the query was equal to what we expected.  

```python
def test_model_author_3(self):
    with app.app_context():
        testauthor = Author.query.filter_by(
            first_name='Paula', last_name='Hawkins')
        self.assertEqual(
            testauthor[0].Books[0].title, 'THE GIRL ON THE TRAIN')

```

Then, for each model, to_dict() method was tested by creating an arbitrary model objects to see if the resulting dictionary had same attributes as the original object.

```python
def test_author_to_dict_1(self):
    with app.app_context():
        testauthor = Author(id=1, first_name='Anthony', last_name='Doerr')
        dictauthor = testauthor.to_dict()
        self.assertEqual(testauthor.first_name, dictauthor['first_name'])
```

Similar tests were written for the Book model. These unit tests make sure that queries will give us the correct results with expected values. Coverage3 shows us how much of the code is actually executed and tested.  