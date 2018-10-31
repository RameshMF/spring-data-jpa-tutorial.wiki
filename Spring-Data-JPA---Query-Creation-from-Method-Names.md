In this article, we will learn how we can create query methods by using the query generation from the method name strategy.

Spring Data JPA offers various ways to create a query. In this article, we will focus on how to generate a query using method name strategy.

The following simple example shows what a JPA query method translates into:

```java
public interface UserRepository extends Repository<User, Long> {
  List<User> findByEmailAddressAndLastname(String emailAddress, String lastname);
}
```
Spring Data JPA creates a query using the JPA criteria API from this, but, essentially, this translates into the following query: select u from User u where u.emailAddress = ?1 and u.lastname = ?2.

## Supported keywords inside method names
The following table describes the keywords supported for JPA and what a method containing that keyword translates to:

diagram here

Let's create example to demonstrate the usage of above all keywords. Before creating UserRepository, let's create User JPA entity on which we will perform database operations.

### JPA Entity - User.java
```java
package net.guides.springboot2.springboottestingexamples.model;

import java.util.Date;

import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.Table;

@Entity
@Table(name = "users")
public class User {
	private long id;
	private String firstname;
	private String lastname;
	private Date startDate;
	private int age;
	private int active;

	@Id
	@GeneratedValue(strategy = GenerationType.AUTO)
	public long getId() {
		return id;
	}

	public void setId(long id) {
		this.id = id;
	}

	public String getFirstname() {
		return firstname;
	}

	public void setFirstname(String firstname) {
		this.firstname = firstname;
	}

	public String getLastname() {
		return lastname;
	}

	public void setLastname(String lastname) {
		this.lastname = lastname;
	}

	public Date getStartDate() {
		return startDate;
	}

	public void setStartDate(Date startDate) {
		this.startDate = startDate;
	}

	public int getAge() {
		return age;
	}

	public void setAge(int age) {
		this.age = age;
	}

	public int getActive() {
		return active;
	}

	public void setActive(int active) {
		this.active = active;
	}
}
```
### Spring Data JPA Repository - UserRepository.java
```java

import java.util.Collection;
import java.util.Date;
import java.util.Optional;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import net.guides.springboot2.springboottestingexamples.model.User;

/**
 * UserRepository demonstrates the method name query generation. 
 * @author Ramesh Fadatare
 *
 */
@Repository
public interface UserRepository extends JpaRepository<User, Long> {
	Optional<User> findByLastnameAndFirstname(String firstname, String lastname);

	Optional<User> findByLastnameOrFirstname(String firstname, String lastname);

	Optional<User> findByStartDateBetween(Date date1, Date date2);

	Optional<User> findByAgeLessThan(int age);

	Optional<User> findByAgeLessThanEqual(int age);

	Optional<User> findByAgeGreaterThan(int age);

	Optional<User> findByAgeGreaterThanEqual(int age);

	Optional<User> findByStartDateAfter(Date date);

	Optional<User> findByStartDateBefore(Date date);

	Optional<User> findByAgeIsNull();

	Optional<User> findByFirstnameLike(String firstname);

	Optional<User> findByFirstnameNotLike(String firstname);

	Optional<User> findByFirstnameStartingWith(String firstname);

	Optional<User> findByFirstnameEndingWith(String firstname);

	Optional<User> findByFirstnameContaining(String firstname);

	Optional<User> findByAgeOrderByLastnameDesc(int age);

	Optional<User> findByLastnameNot(String lastname);

	Optional<User> findByAgeIn(Collection<Integer> ages);

	Optional<User> findByAgeNotIn(Collection<Integer> ages);

	Optional<User> findByActiveTrue(String firstname);

	Optional<User> findByActiveFalse(String firstname);

	Optional<User> findByFirstnameIgnoreCase(String firstname);
}

```
## Rules for Creating Query Methods 
The query generation from the method name is a query generation strategy where the invoked query is derived from the name of the query method.

We can create query methods that use this strategy by following these rules:

* The name of our query method must start with one of the following prefixes: find…By, read…By, query…By, count…By, and get…By.
* If we want to limit the number of returned query results, we can add the First or the Top keyword before the first By word. If we want to get more than one result, we have to append the optional numeric value to the First and the Top keywords. For example, findTopBy, findTop1By, findFirstBy, and findFirst1By all return the first entity that matches the specified search criteria.
* If we want to select unique results, we have to add the Distinct keyword before the first By word. For example, findTitleDistinctBy or findDistinctTitleBy means that we want to select all unique titles that are found from the database.
* We must add the search criteria of our query method after the first By word. We can specify the search criteria by combining property expressions with the supported keywords.
* If our query method specifies x search conditions, we must add x method parameters to it. In other words, the number of method parameters must be equal than the number of search conditions. Also, the method parameters must be given in the same order than the search conditions.
* We must set the return type of the query method by following the rules that were described in the previous part of this tutorial.

## Reference
https://www.petrikainulainen.net/programming/spring-framework/spring-data-jpa-tutorial-creating-database-queries-from-method-names/