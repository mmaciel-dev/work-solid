# Sistema Esportivo Educacional — Aplicando SOLID na Pratica

## Sobre o projeto

Sistema REST educacional desenvolvido em duas versoes para demonstrar na pratica o impacto dos principios SOLID no design de software.

- `sistema-esportivo` — versao original, intencional e propositalmente problematica.
- `sistema-esportivo-solid` — versao refatorada com separacao correta de responsabilidades.

Tecnologias: Java, Spring Boot, Spring Data JPA, H2 (banco em memoria).

---

## O problema central — a "God Class"

Toda a logica do sistema foi concentrada em uma unica classe: `SistemaEsportivoController`. Ela acumula responsabilidades que nao sao dela: controla HTTP, valida dados, aplica regras de negocio, persiste informacoes em memoria e ainda gera IDs. Isso caracteriza uma "God Class" — uma classe que sabe e faz tudo.

```java
@RestController
@RequestMapping("/api")
public class SistemaEsportivoController {

    // persistencia de todos os recursos hardcoded no controller
    private final Map<Long, Esporte> esportes = new HashMap<>();
    private final Map<Long, Conteudo> conteudos = new HashMap<>();
    private final Map<Long, Professor> professores = new HashMap<>();
    private final Map<Long, Aula> aulas = new HashMap<>();

    // geracao de ID tambem e responsabilidade do controller?
    private Long esporteIdCounter = 1L;
    private Long conteudoIdCounter = 1L;
    private Long professorIdCounter = 1L;
    private Long aulaIdCounter = 1L;

    // inicializacao de dados dentro do construtor do controller
    public SistemaEsportivoController() {
        inicializarDadosExemplo();
    }
}
```

As secoes a seguir analisam cada violacao de forma direta: o problema, onde ele aparece no codigo e como foi resolvido.

---

## SRP — Single Responsibility Principle

### O problema

Uma classe deve ter uma unica razao para mudar. Se ela muda por varios motivos diferentes, ela esta acumulando responsabilidades que nao sao dela.

### Onde aparece

O metodo `criarEsporte` faz cinco coisas ao mesmo tempo dentro de uma unica classe: valida entrada, aplica regra de negocio, gera ID, persiste dados e controla a resposta HTTP.

```java
// SistemaEsportivoController.java
@PostMapping("/esportes")
public ResponseEntity<?> criarEsporte(@RequestBody Esporte esporte) {

    // RESPONSABILIDADE 1 — validacao de entrada (deveria estar no service ou no dominio)
    if (esporte.getNome() == null || esporte.getNome().trim().isEmpty()) {
        return ResponseEntity.badRequest().body("Erro: Nome e obrigatorio");
    }
    if (esporte.getCategoria() == null || esporte.getCategoria().trim().isEmpty()) {
        return ResponseEntity.badRequest().body("Erro: Categoria e obrigatoria");
    }

    // RESPONSABILIDADE 2 — regra de negocio (verificar duplicidade)
    for (Esporte e : esportes.values()) {
        if (e.getNome().equalsIgnoreCase(esporte.getNome())) {
            return ResponseEntity.badRequest().body("Erro: Ja existe um esporte com este nome");
        }
    }

    // RESPONSABILIDADE 3 — geracao de ID
    esporte.setId(esporteIdCounter++);

    // RESPONSABILIDADE 4 — persistencia de dados
    esportes.put(esporte.getId(), esporte);

    // RESPONSABILIDADE 5 — controle da resposta HTTP
    return ResponseEntity.status(HttpStatus.CREATED).body(esporte);
}
```

Qualquer mudanca — no banco, na validacao, na regra de negocio ou no codigo HTTP — obriga a modificar essa mesma classe, aumentando o risco de introducao de bugs.

### A resolucao

Cada responsabilidade foi separada em sua propria classe com proposito unico.

**Controller** — recebe a requisicao, chama o service, devolve a resposta. Nada mais.

```java
// EsporteController.java
@RestController
@RequestMapping("/api/esportes")
public class EsporteController {

    @Autowired
    private EsporteService esporteService;

    @PostMapping
    public ResponseEntity<Esporte> criarEsporte(@RequestBody EsporteRequest request) {
        try {
            Esporte esporte = esporteService.criarEsporte(request.getNome(), request.getCategoria());
            return ResponseEntity.status(HttpStatus.CREATED).body(esporte);
        } catch (Exception e) {
            return ResponseEntity.status(HttpStatus.BAD_REQUEST).build();
        }
    }

    @GetMapping
    public ResponseEntity<List<Esporte>> listarTodos() {
        return ResponseEntity.ok(esporteService.listarTodos());
    }

    @GetMapping("/{id}")
    public ResponseEntity<Esporte> buscarPorId(@PathVariable Long id) {
        return esporteService.buscarPorId(id)
            .map(ResponseEntity::ok)
            .orElse(ResponseEntity.notFound().build());
    }

    @PutMapping("/{id}")
    public ResponseEntity<Esporte> atualizar(@PathVariable Long id, @RequestBody EsporteRequest request) {
        try {
            return ResponseEntity.ok(esporteService.atualizarEsporte(id, request.getNome(), request.getCategoria()));
        } catch (Exception e) {
            return ResponseEntity.notFound().build();
        }
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> excluir(@PathVariable Long id) {
        try {
            esporteService.excluirEsporte(id);
            return ResponseEntity.noContent().build();
        } catch (Exception e) {
            return ResponseEntity.notFound().build();
        }
    }
}
```

**Service** — concentra as regras de negocio. Nao sabe nada de HTTP, nao conhece o banco.

```java
// EsporteService.java
@Service
public class EsporteService {

    @Autowired
    private EsporteRepository esporteRepository;

    public Esporte criarEsporte(String nome, String categoria) {
        return esporteRepository.save(new Esporte(nome, categoria));
    }

    public List<Esporte> listarTodos() {
        return esporteRepository.findAll();
    }

    public Optional<Esporte> buscarPorId(Long id) {
        return esporteRepository.findById(id);
    }

    public Esporte atualizarEsporte(Long id, String nome, String categoria) {
        Esporte esporte = esporteRepository.findById(id)
            .orElseThrow(() -> new RuntimeException("Esporte nao encontrado com ID: " + id));
        esporte.setNome(nome);
        esporte.setCategoria(categoria);
        return esporteRepository.save(esporte);
    }

    public void excluirEsporte(Long id) {
        if (!esporteRepository.existsById(id)) {
            throw new RuntimeException("Esporte nao encontrado com ID: " + id);
        }
        esporteRepository.deleteById(id);
    }
}
```

Agora cada classe tem uma unica razao para mudar: o controller muda se a API mudar, o service muda se a regra de negocio mudar, o repositorio muda se a persistencia mudar.

---

## DIP — Dependency Inversion Principle

### O problema

Modulos de alto nivel (regras de negocio) nao devem depender de modulos de baixo nivel (persistencia). Ambos devem depender de abstracoes — ou seja, interfaces.

### Onde aparece

O controller depende diretamente de `HashMap`, uma implementacao concreta e especifica. Nao existe interface, nao existe contrato — o codigo inteiro esta amarrado a essa escolha.

```java
// SistemaEsportivoController.java
// dependencia direta de implementacao concreta — sem abstracao, sem interface
private final Map<Long, Esporte> esportes = new HashMap<>();
private final Map<Long, Professor> professores = new HashMap<>();
private final Map<Long, Aula> aulas = new HashMap<>();
```

Trocar para qualquer outro mecanismo de persistencia (banco relacional, Redis, arquivo) exigiria reescrever o controller inteiro.

### A resolucao

A interface foi criada no dominio — o contrato que define o que o repositorio faz, sem dizer como. O service conhece apenas a interface.

```java
// domain/repository/EsporteRepository.java
public interface EsporteRepository {
    Esporte save(Esporte esporte);
    Optional<Esporte> findById(Long id);
    List<Esporte> findAll();
    List<Esporte> findByCategoria(String categoria);
    Optional<Esporte> findByNome(String nome);
    void deleteById(Long id);
    boolean existsById(Long id);
}
```

A implementacao concreta fica isolada na camada de infraestrutura. Se o banco mudar, so esta classe muda — service e controller nao sao tocados.

```java
// infrastructure/repository/JpaEsporteRepository.java
@Repository
public interface JpaEsporteRepository extends JpaRepository<Esporte, Long>, EsporteRepository {
    @Override
    List<Esporte> findByCategoria(String categoria);

    @Override
    Optional<Esporte> findByNome(String nome);
}
```

O service injeta a interface, nao a implementacao. O Spring cuida de injetar a implementacao correta em tempo de execucao.

```java
@Service
public class EsporteService {
    @Autowired
    private EsporteRepository esporteRepository; // interface, nao JpaEsporteRepository
}
```

---

## OCP — Open/Closed Principle

### O problema

O sistema deve ser aberto para extensao e fechado para modificacao. Novas funcionalidades nao devem exigir que codigo existente e funcionando seja alterado.

### Onde aparece

Na versao original, nao existe nenhuma abstracao. Para qualquer mudanca — nova regra de validacao, novo tipo de persistencia, novo comportamento de busca — e obrigatorio abrir a classe `SistemaEsportivoController` e modificar o que ja existe. Qualquer alteracao pode quebrar o que funcionava.

```java
// SistemaEsportivoController.java
// para adicionar busca por categoria, e necessario modificar esta mesma classe
@GetMapping("/esportes")
public ResponseEntity<?> listarEsportes() {
    return ResponseEntity.ok(new ArrayList<>(esportes.values()));
    // nao ha como estender sem modificar
}
```

### A resolucao

Com a interface `EsporteRepository` definindo o contrato, e possivel criar novas implementacoes sem tocar no que ja existe. O service continua funcionando com qualquer implementacao que respeite o contrato.

```
Hoje:   EsporteService → EsporteRepository ← JpaEsporteRepository (H2)

Amanha: EsporteService → EsporteRepository ← MongoEsporteRepository (MongoDB)
                                            ← CacheEsporteRepository (Redis)
```

Nenhuma linha do service ou do controller precisa mudar. So adiciona uma nova implementacao da interface.

---

## Outros problemas decorrentes da versao original

- **Codigo duplicado:** as validacoes de `nome` e `categoria` se repetem literalmente em todos os metodos de criacao — esportes, professores, aulas e conteudos.
- **Testabilidade zero:** impossivel testar a regra de negocio isoladamente — ela esta misturada com HTTP e persistencia no mesmo metodo.
- **Alto acoplamento:** qualquer mudanca em uma parte impacta tudo ao redor.
- **Baixa coesao:** a classe nao tem um proposito claro, ela apenas acumula responsabilidades.

---

## Comparacao final

| Criterio | Versao original | Versao refatorada |
|---|---|---|
| Organizacao | Tudo em uma classe | Camadas separadas por responsabilidade |
| Acoplamento | Alto — tudo interligado | Baixo — camadas se comunicam por interfaces |
| Testabilidade | Impossivel testar partes isoladamente | Cada camada testavel de forma independente |
| Extensibilidade | Exige modificar codigo existente | Basta adicionar nova implementacao |
| Persistencia | HashMap hardcoded | Qualquer implementacao de `EsporteRepository` |
| Manutencao | Alto risco de regressao | Mudancas localizadas e seguras |

---

## Endpoints

Base: `http://localhost:8080/api/esportes`

| Metodo | Rota | Descricao |
|---|---|---|
| POST | /api/esportes | Criar esporte |
| GET | /api/esportes | Listar todos |
| GET | /api/esportes/{id} | Buscar por ID |
| GET | /api/esportes/categoria/{categoria} | Filtrar por categoria |
| GET | /api/esportes/nome/{nome} | Buscar por nome |
| PUT | /api/esportes/{id} | Atualizar |
| DELETE | /api/esportes/{id} | Remover |

---

## Como executar

```bash
# Versao original (antes — com problemas)
cd sistema-esportivo
mvn spring-boot:run

# Versao refatorada (depois — com SOLID)
cd sistema-esportivo-solid
mvn spring-boot:run
```
