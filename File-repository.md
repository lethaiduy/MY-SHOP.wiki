package trainee.repository;


import java.util.List;

import org.springframework.data.repository.CrudRepository;
import org.springframework.data.rest.core.annotation.RepositoryRestResource;

import trainee.domain.Fbcompany;
@RepositoryRestResource
public interface FbcompanyRepository extends CrudRepository<Fbcompany, Long> {
	Fbcompany findById(String id);

	List<Fbcompany> findAll();
	Fbcompany findByCompanyId(String companyId);
}
