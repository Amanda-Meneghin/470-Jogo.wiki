Fase 2: A segunda fase se passará no Parque Nascente do rio Tietê, um ambiente com muitas árvores e inimigos voadores, sendo uma fase predominantemente de tiros. Os animais que utilizaremos serão o Falcão, a Cabeça Seca e o João-de-Barro, sendo o Falcão um mini chefe da fase. A música que incluiremos nesta fase será 'Welcome To The Jungle' do Guns N' Roses. Essa música foi escolhida por ser mais agitada e representar melhor a natureza do ambiente onde o protagonista se encontra. Além disso, o título da música, em tradução literal, significa 'Bem-Vindo à Selva', o que se alinha perfeitamente com o cenário da fase.

## Personagens

### Zeca, O Falcão
![01a67eb7-168b-4ac7-a39b-d4d0b49d2a1b](https://github.com/Amanda-Meneghin/470-Jogo/assets/127865406/f871962b-e9f3-422c-af3c-cd924880e7c3)

![sprite_falcão0](https://github.com/user-attachments/assets/de8d30e7-3e86-4799-8d66-ea625022e653)

Zeca, o Falcão, é o chefe da segunda fase do jogo, localizada no parque ao lado da nascente do Rio Tietê. Ele é um falcão humanoide astuto e imponente, que representa um desafio significativo para o protagonista. Sua personalidade combina características de astúcia, orgulho e ferocidade.

Arrogante e Orgulhoso: Zeca é extremamente orgulhoso de suas habilidades de voo e caça. Ele tem uma atitude arrogante, sempre subestimando seus adversários e vangloriando-se de suas conquistas. Sua confiança muitas vezes beira a presunção.

"Você acha que pode me derrotar? Ridículo! Eu sou Zeca, o mestre dos ares!"

### Os Cabeça Seca
![f0d1a369-df10-4a7a-899f-e7c55043fe3c](https://github.com/Amanda-Meneghin/470-Jogo/assets/127865406/eca95657-b451-4988-9f23-e1ba581236b4)

![sprite_CbeçaSeca0](https://github.com/user-attachments/assets/0e42ecf4-6ff8-4821-b02a-e36c3913cc57)

As Aves Cabeça-Seca são um grupo de aves humanoides que servem como subordinadas leais a Zeca, o Falcão. Estas aves têm uma aparência distintiva e uma personalidade que reflete sua dedicação ao seu líder e sua eficácia em combate e patrulha.

Disciplinadas e Leais: As Aves Cabeça-Seca são extremamente leais a Zeca. Elas seguem suas ordens com precisão militar e têm um forte senso de disciplina. Sua lealdade é inquestionável, e elas estão dispostas a sacrificar-se para proteger seu líder e seu território.

"Ataquem em formação, não dêem chance ao inimigo!"

### Jão, o João-de-Barro
![45255915-3a4b-4ed6-a0e6-358868446176](https://github.com/Amanda-Meneghin/470-Jogo/assets/127865406/3354da9b-2271-4722-aaeb-18ed7709365e)

![sprite_joão00](https://github.com/user-attachments/assets/8ec3783f-2622-4d89-a664-77ea3e49f76e)

Jão, o João-de-Barro, é o guardião leal da sala de Zeca, o Falcão. Ele é uma figura respeitada por sua inteligência, dedicação e habilidades de construção. A personalidade de Jão reflete um equilíbrio entre um artesão meticuloso e um guerreiro determinado.

Diligente e Meticuloso: Jão é extremamente diligente em suas tarefas. Como um João-de-Barro, ele tem um talento natural para construção e arquitetura, criando estruturas complexas e seguras para proteger a sala de Zeca. Sua atenção aos detalhes é impecável, garantindo que cada tijolo e cada parede estejam perfeitos.

"Pode tentar entrar, mas encontrará mais do que simples paredes."

"Minha construção é minha honra. Não permitirei que a destrua."

## Cenário 

Para a fase 2, a escolha do verde escuro para as arvores representa vida e marrom para os troncos está associado a terra, assim trazendo a harmonia de um ambiente natural e tranquilo, e o azul para o rio como um complementar trazendo serenidade.

![Fase 2](https://github.com/Amanda-Meneghin/470-Jogo/assets/127872372/ac87f934-df4a-49ca-b4ad-c3a4cc89e818)

![Cena floresta](https://github.com/user-attachments/assets/962af30d-64f0-400b-8af6-4c3b5af8da8b)

![Cena casa](https://github.com/user-attachments/assets/9d551d14-de7a-439d-9957-7e93247784da)

## Assets usados

![Assets1](https://github.com/user-attachments/assets/5cc48770-7a5c-4380-866c-f8dfaaf7b0c3)

![Assets2](https://github.com/user-attachments/assets/80670c6d-2c20-4ea0-95e4-4daac6d907d0)

## Jogabilidade

O exercito de cabeça-seca iram atacar estrategicamente avançando dando bicadas, em seguida o João-de-Barro irá atacar usando uma mochila cheia de barro que está ligada a uma arma que será usado para o ataque, e o falcão irá ficar voando e no seu ataque avança para baixo focando no protagonista dando bicadas também. 

## Link do Drive(Atualizado)
- [Fase 2](https://drive.google.com/file/d/1PhJy04G9tSpwcmZHUgthTZQW6hzOO-Ce/view?usp=drive_link)

## Link do Vídeo(Atualizado)
- https://youtu.be/o1dkvqlMiSw

## Códigos

## Cena da Floresta

### Movimentação do Jogador

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;

public class PlayerMove1 : MonoBehaviour
{
    public float speed = 5f; // Velocidade do personagem
    public float jumpForce = 2f; // Força do pulo ajustada
    public LayerMask groundLayer; // Layer para verificar se o personagem está no chão
    public Transform groundCheck; // Transform para verificar se o personagem está no chão
    public float groundCheckRadius = 0.2f; // Raio para a checagem de chão

    private Rigidbody2D rb;
    private Vector2 movement;
    private bool isGrounded;

    void Start()
    {
        rb = GetComponent<Rigidbody2D>();
        rb.constraints = RigidbodyConstraints2D.FreezeRotation; // Congela a rotação
        if (groundCheck == null)
        {
            Debug.LogError("GroundCheck Transform not assigned in the inspector.");
        }
    }

    void Update()
    {
        // Obtém a entrada do teclado para movimento horizontal
        movement.x = Input.GetAxisRaw("Horizontal");

        // Verifica se a barra de espaço foi pressionada e se o personagem está no chão
        if (Input.GetKeyDown(KeyCode.Space) && isGrounded)
        {
            Debug.Log("Space pressed and character is grounded.");
            Jump();
        }
    }

    void FixedUpdate()
    {
        // Aplica a movimentação horizontal ao Rigidbody2D
        rb.velocity = new Vector2(movement.x * speed, rb.velocity.y);
    }

    private void Jump()
    {
        Debug.Log("Jump called with force: " + jumpForce); // Verifica a força aplicada
        rb.AddForce(Vector2.up * jumpForce, ForceMode2D.Impulse);
        isGrounded = false; // Define que o personagem não está mais no chão
    }

    private void LateUpdate()
    {
        // Verifica se o personagem está tocando o chão usando um OverlapCircle
        isGrounded = Physics2D.OverlapCircle(groundCheck.position, groundCheckRadius, groundLayer);
        Debug.Log("Is Grounded: " + isGrounded); // Verifica se a detecção do chão está funcionando
    }

    void OnDrawGizmosSelected()
    {
        // Desenha uma esfera na cena para verificar o raio do chão
        if (groundCheck != null)
        {
            Gizmos.color = Color.red;
            Gizmos.DrawWireSphere(groundCheck.position, groundCheckRadius);
        }
    }
}

### Vida do Jogador

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;
    using UnityEngine.SceneManagement; // Importa a biblioteca necessária para carregar e reiniciar cenas

public class PlayerHealth1 : MonoBehaviour
{
    public int maxHealth = 100; // Vida máxima do jogador
    private int currentHealth; // Vida atual do jogador

    void Start()
    {
        // Ao iniciar o jogo, a vida do player é cheia
        currentHealth = maxHealth;
    }

    // Método para causar dano ao jogador
    public void TakeDamage(int damage)
    {
        currentHealth -= damage;
        Debug.Log("Player tomou " + damage + " de dano. Vida restante: " + currentHealth);

        // Se a vida do jogador chegar a 0, ele morre
        if (currentHealth <= 0)
        {
            Die();
        }
    }

    // Método para curar o jogador
    public void Heal(int healingAmount)
    {
        currentHealth += healingAmount;

        // Impede que a vida exceda o máximo
        if (currentHealth > maxHealth)
        {
            currentHealth = maxHealth;
        }

        Debug.Log("Player foi curado em " + healingAmount + ". Vida atual: " + currentHealth);
    }

    // Método para matar o jogador
    void Die()
    {
        Debug.Log("O jogador morreu!");
        RestartLevel(); // Chama o método que reinicia a fase
    }

    // Método para reiniciar a fase
    void RestartLevel()
    {
        // Obtém o nome da cena atual e recarrega a mesma cena
        SceneManager.LoadScene(SceneManager.GetActiveScene().name);
    }
}

### Ataque do Jogador

    using UnityEngine;

public class PlayerAttack1 : MonoBehaviour
{
    public int attackDamage = 10;
    public Transform attackPoint;
    public float attackRange = 0.5f;
    public LayerMask enemyLayers;

    void Update()
    {
        if (Input.GetKeyDown(KeyCode.E))
        {
            Attack();
        }
    }

    void Attack()
    {
        Collider2D[] hitEnemies = Physics2D.OverlapCircleAll(attackPoint.position, attackRange, enemyLayers);

        foreach (Collider2D enemy in hitEnemies)
        {
            enemy.GetComponent<EnemyHealth1>().TakeDamage(attackDamage);
        }
    }

    void OnDrawGizmosSelected()
    {
        if (attackPoint == null)
            return;

        Gizmos.DrawWireSphere(attackPoint.position, attackRange);
    }
}

### Movimento do Inimigo

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;

public class InimigoMovimento : MonoBehaviour
{
    public float velocidade = 2f;
    public Transform detectorDeChao;
    public float distanciaDoChao = 2f;
    public LayerMask camadaDoChao;

    private bool movendoParaDireita = true;

    void Update()
    {
        // Movimento do inimigo na direção horizontal
        transform.Translate(Vector2.left * velocidade * Time.deltaTime);

        // Criação do Raycast para detectar o chão
        RaycastHit2D informacaoChao = Physics2D.Raycast(detectorDeChao.position, Vector2.down, distanciaDoChao, camadaDoChao);

        // Verificação se o Raycast não encontrou o chão
        if (!informacaoChao.collider)
        {
            if (movendoParaDireita)
            {
                // Inverte a direção para a esquerda
                transform.eulerAngles = new Vector3(0, -180, 0);
                movendoParaDireita = false;
            }
            else
            {
                // Inverte a direção para a direita
                transform.eulerAngles = new Vector3(0, 0, 0);
                movendoParaDireita = true;
            }
        }
    }
}

### Vida do Inimigo

    using UnityEngine;

public class EnemyHealth1 : MonoBehaviour
{
    public int maxHealth = 50;
    private int currentHealth;

    void Start()
    {
        currentHealth = maxHealth;
    }

    public void TakeDamage(int damage)
    {
        currentHealth -= damage;
        Debug.Log($"{gameObject.name} took {damage} damage! Current health: {currentHealth}");

        if (currentHealth <= 0)
        {
            Die();
        }
    }

    void Die()
    {
        Debug.Log($"{gameObject.name} has died!");


        Destroy(gameObject); // Destrói o objeto após a morte
    }
}

### Ataque do Inimigo

using UnityEngine;

public class EnemyAttack1 : MonoBehaviour
{
    public int damage = 20;

    void OnCollisionEnter2D(Collision2D collision)
    {
        if (collision.gameObject.CompareTag("Player"))
        {
            PlayerHealth1 playerHealth = collision.gameObject.GetComponent<PlayerHealth1>();
            if (playerHealth != null)
            {
                playerHealth.TakeDamage(damage);
            }
        }
    }
}

### Troca de Cena

using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement; // Necessário para carregar cenas

public class SceneChangerOnCollision2 : MonoBehaviour
{
    public string sceneName = "Floresta";  // Nome da cena que será carregada

    // Este método é chamado quando algo colide com o Collider deste objeto
    void OnTriggerEnter2D(Collider2D other)
    {
        // Verifica se o objeto que colidiu é o player
        if (other.CompareTag("Player"))
        {
            // Troca para a cena especificada
            SceneManager.LoadScene(sceneName);
        }
    }
}

### Script da música 

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class AudioLoop2 : MonoBehaviour
{
    public AudioClip audioClip;  // Referência ao arquivo de áudio
    private AudioSource audioSource;  // Referência ao componente AudioSource

    void Start()
    {
        // Adiciona o componente AudioSource se não existir
        audioSource = gameObject.AddComponent<AudioSource>();

        // Atribui o áudio ao AudioSource
        audioSource.clip = audioClip;

        // Certifica-se de que o áudio será reproduzido em loop
        audioSource.loop = true;

        // Toca o áudio
        audioSource.Play();
    }
}

### Vida da Capivara

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class CapivaraHealth : MonoBehaviour
{
    // Método chamado quando há uma colisão
    private void OnCollisionEnter2D(Collision2D collision)
    {
        // Verifica se o objeto colidido tem a tag "Inimigo" e a layer "Inimigo"
        if (collision.gameObject.CompareTag("Inimigo") && collision.gameObject.layer == LayerMask.NameToLayer("Inimigo"))
        {
            Debug.Log("A capivara morreu!");
            Destroy(gameObject); // Destrói a capivara (ou seja, o sprite dela)
        }
    }
}

## Cena da Casa

### Movimentação do Jogador

using UnityEngine;

public class PlayerMovement2 : MonoBehaviour
{
    public float moveSpeed = 5f;  // Velocidade de movimento horizontal
    public float jumpForce = 5f;  // Força do pulo
    private bool isGrounded = true;  // Verifica se o personagem está no chão

    private Rigidbody2D rb;

    void Start()
    {
        rb = GetComponent<Rigidbody2D>();  // Obtém o componente Rigidbody2D
    }

    void Update()
    {
        // Movimento horizontal
        float moveInput = Input.GetAxis("Horizontal");
        rb.velocity = new Vector2(moveInput * moveSpeed, rb.velocity.y);

        // Pulo
        if (Input.GetKeyDown(KeyCode.Space) && isGrounded)
        {
            rb.AddForce(new Vector2(0f, jumpForce), ForceMode2D.Impulse);
            isGrounded = false;
        }
    }

    private void OnCollisionEnter2D(Collision2D collision)
    {
        // Verifica se o personagem está colidindo com o chão para permitir o pulo novamente
        if (collision.gameObject.CompareTag("Ground"))
        {
            isGrounded = true;
        }
    }
}

### Vida do Jogador

using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement; // Importa a biblioteca necessária para carregar e reiniciar cenas

public class PlayerHealth2 : MonoBehaviour
{
    public int maxHealth = 100; // Vida máxima do jogador
    private int currentHealth; // Vida atual do jogador

    void Start()
    {
        // Ao iniciar o jogo, a vida do player é cheia
        currentHealth = maxHealth;
    }

    // Método para causar dano ao jogador
    public void TakeDamage(int damage)
    {
        currentHealth -= damage;
        Debug.Log("Player tomou " + damage + " de dano. Vida restante: " + currentHealth);

        // Se a vida do jogador chegar a 0, ele morre
        if (currentHealth <= 0)
        {
            Die();
        }
    }

    // Método para curar o jogador
    public void Heal(int healingAmount)
    {
        currentHealth += healingAmount;

        // Impede que a vida exceda o máximo
        if (currentHealth > maxHealth)
        {
            currentHealth = maxHealth;
        }

        Debug.Log("Player foi curado em " + healingAmount + ". Vida atual: " + currentHealth);
    }

    // Método para matar o jogador
    void Die()
    {
        Debug.Log("O jogador morreu!");
        RestartLevel(); // Chama o método que reinicia a fase
    }

    // Método para reiniciar a fase
    void RestartLevel()
    {
        // Obtém o nome da cena atual e recarrega a mesma cena
        SceneManager.LoadScene(SceneManager.GetActiveScene().name);
    }
}

### Ataque do Jogador

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class PlayerAttack2 : MonoBehaviour
{
    public int attackDamage = 10;
    public Transform attackPoint;
    public float attackRange = 0.5f;
    public LayerMask enemyLayers;

    void Update()
    {
        if (Input.GetKeyDown(KeyCode.E))
        {
            Attack();
        }
    }

    void Attack()
    {
        Collider2D[] hitEnemies = Physics2D.OverlapCircleAll(attackPoint.position, attackRange, enemyLayers);

        foreach (Collider2D enemy in hitEnemies)
        {
            enemy.GetComponent<EnemyHealth2>().TakeDamage(attackDamage);
        }
    }

    void OnDrawGizmosSelected()
    {
        if (attackPoint == null)
            return;

        Gizmos.DrawWireSphere(attackPoint.position, attackRange);
    }
}

### Vida do Inimigo

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class EnemyHealth2 : MonoBehaviour
{
    public int maxHealth = 50;
    private int currentHealth;

    void Start()
    {
        currentHealth = maxHealth;
    }

    public void TakeDamage(int damage)
    {
        currentHealth -= damage;
        Debug.Log($"{gameObject.name} took {damage} damage! Current health: {currentHealth}");

        if (currentHealth <= 0)
        {
            Die();
        }
    }

    void Die()
    {
        Debug.Log($"{gameObject.name} has died!");


        Destroy(gameObject); // Destrói o objeto após a morte
    }
}

### Ataque do Inimigo

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class EnemyAttack2 : MonoBehaviour
{
    public int damage = 20;

    void OnCollisionEnter2D(Collision2D collision)
    {
        if (collision.gameObject.CompareTag("Player"))
        {
            PlayerHealth2 playerHealth = collision.gameObject.GetComponent<PlayerHealth2>();
            if (playerHealth != null)
            {
                playerHealth.TakeDamage(damage);
            }
        }
    }
}

### Troca de Cena