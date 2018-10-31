Spring Data JPA module deals with enhanced support for JPA based data access layers. It makes it easier to build Spring-powered applications that use data access technologies.

Implementing a data access layer of an application has been cumbersome for quite a while. A too much boilerplate code has to be written to execute simple queries as well as perform pagination, and auditing. Spring Data JPA aims to significantly improve the implementation of data access layers by reducing the effort to the amount that’s actually needed. As a developer, you write your repository interfaces, including custom finder methods, and Spring will provide the implementation automatically.
## What Spring Data JPA?
Spring Data JPA is not a JPA provider. It is library/framework that adds an extra layer of abstraction on the top of our JPA provider(like Hibernate). If we decide to use Spring Data JPA, the repository layer of our application contains three layers that are described in the following:

diagram here

1. Spring Data JPA provides support for creating JPA repositories by extending the Spring Data repository interfaces.
1. Spring Data Commons provides the infrastructure that is shared by the datastore specific Spring Data projects.
1. The JPA Provider (like hibernate) implements the Java Persistence API.

## Spring Data JPA Features
* Sophisticated support to build repositories based on Spring and JPA

* Support for Querydsl predicates and thus type-safe JPA queries

* Transparent auditing of domain class

* Pagination support, dynamic query execution, ability to integrate custom data access code

* Validation of @Query annotated queries at bootstrap time

* Support for XML based entity mapping

* JavaConfig based repository configuration by introducing @EnableJpaRepositories.

Let's quickly discuss important repositories or interfaces of Spring Data Commons and Spring Data JPA.

## Spring Data Commons Repositories/interfaces
Spring Data Commons is part of the umbrella Spring Data project that provides shared infrastructure across the Spring Data projects. It contains technology neutral repository interfaces as well as a metadata model for persisting Java classes.
Spring Data Commons project provides the following interfaces:

### The Repository<T, ID extends Serializable> interface
The Repository<T, ID extends Serializable> interface is a marker interface that has two purposes:
1. It captures the type of the managed entity and the type of the entity’s id.

2. It helps the Spring container to discover the “concrete” repository interfaces during classpath scanning.

Let's look at the source code of the Repository interface.
```java
package org.springframework.data.repository;

import org.springframework.stereotype.Indexed;

@Indexed
public interface Repository<T, ID> {

}
```
### The CrudRepository<T, ID extends Serializable> interface
The CrudRepository<T, ID extends Serializable> interface provides CRUD operations for the managed entity.

Let's look at the methods/APIs that the CrudRepository interface provides:
```java
package org.springframework.data.repository;

import java.util.Optional;

@NoRepositoryBean
public interface CrudRepository < T, ID > extends Repository < T, ID > {

    <S extends T > S save(S entity);

    <S extends T > Iterable < S > saveAll(Iterable < S > entities);

    Optional < T > findById(ID id);

    boolean existsById(ID id);

    Iterable < T > findAll();

    Iterable < T > findAllById(Iterable < ID > ids);

    long count();

    void deleteById(ID id);

    void delete(T entity);

    void deleteAll();
}
```
Let's look at the usage of each method with description.
1. long	count() - Returns the number of entities available.
1. void	delete(T entity) - Deletes a given entity.
1. void	deleteAll() - Deletes all entities managed by the repository.
1. void	deleteAll(Iterable<? extends T> entities) - Deletes the given entities.
1. void	deleteById(ID id) - Deletes the entity with the given id.
1. boolean	existsById(ID id) - Returns whether an entity with the given id exists.
1. Iterable<T>	findAll() - Returns all instances of the type.
1. Iterable<T>	findAllById(Iterable<ID> ids) - Returns all instances of the type with the given IDs.
1. Optional<T>	findById(ID id) - Retrieves an entity by its id.
1. <S extends T> save(S entity) - Saves a given entity.
1. <S extends T> Iterable<S>	saveAll(Iterable<S> entities) - Saves all given entities.

### The PagingAndSortingRepository<T, ID extends Serializable> interface

The PagingAndSortingRepository<T, ID extends Serializable> interface is extension of CrudRepository to provide additional methods to retrieve entities using the pagination and sorting abstraction.

Let's look at the methods/APIs that the PagingAndSortingRepository interface provides:
```java
package org.springframework.data.repository;

import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;

@NoRepositoryBean
public interface PagingAndSortingRepository < T, ID > extends CrudRepository < T, ID > {

    /**
     * Returns all entities sorted by the given options.
     * 
     * @param sort
     * @return all entities sorted by the given options
     */
    Iterable < T > findAll(Sort sort);

    /**
     * Returns a {@link Page} of entities meeting the paging restriction provided in the {@code Pageable} object.
     * 
     * @param pageable
     * @return a page of entities
     */
    Page < T > findAll(Pageable pageable);
}
```

### The QueryDslPredicateExecutor<T> interface
The QueryDslPredicateExecutor<T> interface is not a “repository interface”. It declares the methods that are used to retrieve entities from the database by using QueryDsl Predicate objects.

Let's look at the methods/APIs that the QueryDslPredicateExecutor interface provides:

```java
package org.springframework.data.querydsl;

import java.util.Optional;

import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;

import com.querydsl.core.types.OrderSpecifier;
import com.querydsl.core.types.Predicate;

public interface QuerydslPredicateExecutor < T > {

    Optional < T > findOne(Predicate predicate);

    Iterable < T > findAll(Predicate predicate);

    Iterable < T > findAll(Predicate predicate, Sort sort);

    Iterable < T > findAll(Predicate predicate, OrderSpecifier << ? > ...orders);

    Iterable < T > findAll(OrderSpecifier << ? > ...orders);

    Page < T > findAll(Predicate predicate, Pageable pageable);

    long count(Predicate predicate);

    boolean exists(Predicate predicate);
}
```

### Spring Data JPA Interfaces
Spring Data JPA module deals with enhanced support for JPA based data access layers.

Spring Data JPA project provides the following interfaces:
### JpaRepository<T, ID extends Serializable> interface
The JpaRepository<T, ID extends Serializable> interface is a JPA specific repository interface that combines the methods declared by the common repository interfaces behind a single interface.

Let's look at the methods/APIs that the JpaRepository interface provides:
```java
package org.springframework.data.jpa.repository;

import java.util.List;

import javax.persistence.EntityManager;

import org.springframework.data.domain.Example;
import org.springframework.data.domain.Sort;
import org.springframework.data.repository.NoRepositoryBean;
import org.springframework.data.repository.PagingAndSortingRepository;
import org.springframework.data.repository.query.QueryByExampleExecutor;

@NoRepositoryBean
public interface JpaRepository < T, ID > extends PagingAndSortingRepository < T, ID > , QueryByExampleExecutor < T > {

    List < T > findAll();

    List < T > findAll(Sort sort);

    List < T > findAllById(Iterable < ID > ids);

    <S extends T > List < S > saveAll(Iterable < S > entities);

    void flush();

    <S extends T > S saveAndFlush(S entity);

    void deleteInBatch(Iterable < T > entities);

    void deleteAllInBatch();

    T getOne(ID id);

    @Override <
    S extends T > List < S > findAll(Example < S > example);

    @Override <
    S extends T > List < S > findAll(Example < S > example, Sort sort);
}
```
### JpaSpecificationExecutor<T> interface

The JpaSpecificationExecutor<T> interface is not a “repository interface”. It declares the methods that are used to retrieve entities from the database by using Specification<T> objects that use the JPA criteria API.

Let's look at the methods/APIs that the JpaSpecificationExecutor interface provides:

```java
package org.springframework.data.jpa.repository;

import java.util.List;
import java.util.Optional;

import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;
import org.springframework.data.jpa.domain.Specification;
import org.springframework.lang.Nullable;

public interface JpaSpecificationExecutor<T> {

	Optional<T> findOne(@Nullable Specification<T> spec);

	List<T> findAll(@Nullable Specification<T> spec);

	Page<T> findAll(@Nullable Specification<T> spec, Pageable pageable);

	List<T> findAll(@Nullable Specification<T> spec, Sort sort);

	long count(@Nullable Specification<T> spec);
}
```
The repository hierarchy looks as follows:

diagram here

## Using Spring Data JPA interfaces
So far, we have seen what is Spring Data JPA and it's main interfaces. Now the question is how to use them. so follow below three steps to use Spring Data JPA repositories/interfaces.

1. Create a repository interface and extend one of the repository interfaces provided by Spring Data.
```java
public interface CustomerRepository extends CrudRepository<Customer, Long> {

}
```
2. Add custom query methods to the created repository interface (if we need them that is).
```java
public interface CustomerRepository extends CrudRepository<Customer, Long> {

    long deleteByLastname(String lastname);

    List<User> removeByLastname(String lastname);

    long countByLastname(String lastname);
}
```
3. Set up Spring to create proxy instances for those interfaces, either with JavaConfig or with XML configuration.

To use Java configuration, create a class similar to the following:
```java
import org.springframework.data.jpa.repository.config.EnableJpaRepositories;

@EnableJpaRepositories
public class Config {}
```
To use XML configuration, define a bean similar to the following:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
   xmlns:jpa="http://www.springframework.org/schema/data/jpa"
   xsi:schemaLocation="http://www.springframework.org/schema/beans
     http://www.springframework.org/schema/beans/spring-beans.xsd
     http://www.springframework.org/schema/data/jpa
     http://www.springframework.org/schema/data/jpa/spring-jpa.xsd">

   <jpa:repositories base-package="com.acme.repositories"/>

</beans>
``` 
4. Inject the repository interface to another component and use the implementation that is provided automatically by Spring.
```java
@Service
public class CustomerServiceImpl implements CustomerService {

    @Autowired
    private CustomerRepository customerRepository;

    @Override
    @Transactional
    public List < Customer > getCustomers() {
        return customerRepository.findAll();
    }

    @Override
    @Transactional
    public void saveCustomer(Customer theCustomer) {
        customerRepository.save(theCustomer);
    }

    @Override
    @Transactional
    public Customer getCustomer(int id) throws ResourceNotFoundException {
        return customerRepository.findById(id).orElseThrow(
            () - > new ResourceNotFoundException(id));
    }

    @Override
    @Transactional
    public void deleteCustomer(int theId) {
        customerRepository.deleteById(theId);
    }
}
```
Let’s move on and summarize what we learned from this blog post.

## Summary of this article
1. Spring Data JPA is not a JPA provider. It simply “hides” the Java Persistence API (and the JPA provider) behind its repository abstraction.
2. We have seen multiple repository interfaces that Spring Data provides and that are used for different purposes.
3. We have discussed briefly how to use these Spring data interfaces with sample code examples.
