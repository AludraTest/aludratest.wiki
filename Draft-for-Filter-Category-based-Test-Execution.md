Test Executors should have a more flexible way of test execution than the static Test Suite concept. This new way should be based on categories for filtering and grouping.

A test class could be annotated like this:

	@TestAttributes({
	@TestAttribute(name = "author", value = "jdoe"),
	@TestAttribute(name = "component", value = "core"),
	@TestAttribute(name = "subcomponent", value = "mail"),
	@TestAttribute(name = "testgroup", value = "UAT"),
	@TestAttribute(name = "status", value = "Draft")
	})
	public class MyTestClass extends AludraTestCase {
	...
	}

Instead of string constants, constants e.g. from interface classes could be used as well, to avoid possible typos:

    @TestAttribute(name = MyTestCategories.AUTHOR, value = MyTestAuthors.JDOE)

Now, the test execution could be triggered with other parameters than the classical -Dsuite parameter. Up to two parameters would be required, one for grouping, one for filtering. 

Filtering:

    author=(jdoe,mmiller);status!=(Draft,InWork);testgroup=UAT

Grouping:

    component,subcomponent,status

This would only include test cases fulfilling the given filtering criteria (all ANDed; an additional | operator to concatenate filters which are combined with OR could also be implemented).
A "test suite" tree like this would be created:

	core
	  user
		Production
		  TestClass4711
			testCase9991
			testCase9992
			...
		ReadyForApproval
	  mail
		Production
		ReadyForApproval
	anotherComponent
	  ...

If no grouping is provided, the fallback could use the packages of the classes. A common root could be determined and removed, and the subpackages under this root are used to build the tree.

## Missing attributes

If an attribute is not set at all for a test class, the value "Unknown" should be used for grouping. For filtering, there should be an explicit placeholder for "not set":

    author=(jdoe,mmiller,[]);status!=(Draft,InWork,[]);testgroup=UAT

Meaning that, as author, only mmiller and jdoe are allowed, or the attribute author must not be set at all.
For status, this must NOT be Draft or InWork, and it MUST be set (the "not set" is explicitly NOT allowed).
