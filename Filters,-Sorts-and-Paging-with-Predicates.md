# Predicates, Sorts and Pages

Predicates are used to filter, sort and page list data.

## 
•	$index - Reference to the argument index order position value in a predicate for filtering and pagination in a repeated Cydran structure.

•	p(n) - utilized in special context of predicate expression formulation to indicate a parameter value representation supplied as an indexed argument to be evaluated as part of the predicate expression.

•	a(), b() - sort parameters.  a and b represent the two elements that the sort function is comparing.

	.withSort("m().doSort(a().sortOrder, b().sortOrder)")

•	m() - Access to the object data

	.withPredicate("$index >= p(0) && $index < p(1)", "m().value0" /*p(0)*/, "m().value1" /*p(1)*/)

!! use strict sometimes is not quoted correctly and should be "use strict" or 'use strict' !!

In your Component:
https://github.com/cydran/cydran-todomvc/blob/master/js/app.js

this.todos = this.repo.getAll();                                   // Master List

this.filtered = cydran.Filters
                …
.builder(this, "m().todos")                           // binds the filter to the todos list.
…
// define the filter
                                                .withPredicate("(p(0) === 'all') || (!v().completed && p(0) === 'active') || (v().completed && p(0) === 'completed')"
, "m().filterVisiblity" /*p(0)*/) 
…
                                                .build();                                                                //return a list object… use .items() to get the elements.


In Your Template:
// https://github.com/cydran/cydran-todomvc/blob/master/index.html

	<ul class="todo-list" c:each="m().filtered.items()" c:each:mode="generated">
		<template c:type="item" c:component="Todo"></template>
	</ul>


        this.list = cydran.Filters
            .builder(this, "m().warehouse.Ingredients")
            .withPredicate("p(0) || (!v().complete && !v().vmi)", "m().PartIssueBo.showAll")
            .withSort("m().doSort(a().sortOrder, b().sortOrder)")
            .build();