Fase 5: A fase final do jogo se passa na Etec basilides de godoy que dentro do jogo será remoldada para ser uma prisão, trazendo diversas referências a filmes brasileiros como carandiru e tropa de elite. Trazendo alguns dos mini chefes anteriores presos e a música que escolhemos para fase essa foi "Diário de um Detento dos racionais mc, o motivo da música ter sido escolhida é autoexplicativo.

## Personagens

### Enilvaldo, o Elefante Albino

![pixil-gif-drawing](https://github.com/user-attachments/assets/e0777b72-c635-40c7-b1de-7708f2ace0f0)

Enivaldo é um elefante albino com olhos vermelhos. A escolha do branco como cor principal para ele, e o vermelho como um detalhe nos olhos, deve-se à frequente utilização do branco como um tom neutro que pode realçar outras cores ao seu redor. O vermelho foi escolhido como um detalhe nos olhos para destacar-se em meio ao branco e transmitir uma sensação de elegância, ao mesmo tempo em que cria uma aura ameaçadora, pois ele será o último inimigo do jogo.

Enilvaldo é um elefante albino imponente e temido que governa a prisão onde se passa a quinta fase do jogo. Sua personalidade é uma mistura de autoridade implacável, astúcia e um senso distorcido de justiça.

Autoritário e Dominador: Enilvaldo exerce autoridade absoluta sobre a prisão e seus habitantes. Ele impõe sua vontade com força bruta e não tolera desafios à sua liderança. Sua presença imponente inspira temor em todos que o rodeiam.

"Nesta prisão, eu sou a lei! Desobedecer minhas ordens é um convite para a dor."

"A justiça será feita, mesmo que eu tenha que derrubar cada parede desta prisão com minhas próprias presas."

### Alinea, a Leoa Desafiadora

![pixil-gif-drawing (1)](https://github.com/user-attachments/assets/bcbeee2e-153b-4ad4-8cb5-1939785e67da)

Leoa terá paletas amarelos/laranjas representado a leveza e criatividade que ela representa para os outros

Alinea é uma leoa corajosa e destemida que serve como uma das subordinadas de Enilvaldo, o Elefante Albino, na prisão. Sua personalidade é marcada por uma mistura de independência, determinação e um senso forte de justiça.

Independente e Corajosa: Alinea é uma líder natural, que prefere seguir seu próprio caminho em vez de se curvar à autoridade de Enilvaldo cegamente. Ela é corajosa e não tem medo de desafiar as ordens injustas do elefante quando necessário.

"Eu posso ter uma juba diferente, mas não vou me curvar à injustiça de Enilvaldo."

"A verdadeira força está em proteger aqueles que não podem se proteger por si mesmos."

### Niviana, a Pantera Sábia

![pixil-gif-drawing](https://github.com/user-attachments/assets/9189e184-8894-45e7-b716-cdea3cd0f961)

Pantera Negra é representada como uma pessoa forte, e o preto representa seu empoderamento e mistério, juntamente com branco de suas roupas que representa leveza e a paz de uma grande sabedoria

Niviana é uma pantera negra imponente e sábia que atua como conselheira de Enilvaldo, o Elefante Albino, na prisão. Além disso, ela desempenha o papel de figura materna e mentora para Alinea, a Leoa Desafiadora. Sua personalidade é marcada por uma sabedoria profunda, compaixão e uma presença tranquila e reconfortante.

Sabedoria Ancestral: Niviana é reverenciada por sua sabedoria e experiência, acumuladas ao longo de muitos anos de vida na prisão. Ela é uma guardiã dos antigos ensinamentos e tradições, e seu conselho é altamente valorizado por Enilvaldo e Alinea.

"Não são nossas cicatrizes que definem quem somos, mas sim como escolhemos curá-las."

"Nos momentos mais sombrios, a luz da sabedoria brilha mais intensamente."

## Cenário

Para a fase 5, como se passa em uma prisão, a cor principal escolhida foi o cinza trazendo um ambiente desanimado e severo, o vermelho nas camas intensifica a sensação de ansiedade mas ao mesmo tempo uma vivacidade, e o marrom para os bancos na área de lazer trazendo um pouco de conforto.

![Fase 5](https://github.com/Amanda-Meneghin/470-Jogo/assets/127872372/d43764f0-86ee-4b59-9468-7042a51c34e0)

![Cena Corredor](https://github.com/user-attachments/assets/2cb60011-a5f3-49a6-a985-f61592d1691e)

![Cena Patio](https://github.com/user-attachments/assets/8ccef9d4-b6da-47e1-a2c1-eaeaa1352688)

## Jogabilidade

O Enivaldo irá atacar dando um dash correndo em direção ao protagonista e junto Alinea ficará perto para dar ataques corpo a corpo, enquanto Niviana ficará dando conselhos de ataques para eles, se aproximando e afastando rapidamente.

## Códigos

## Cena do Corredor

### Vida do Inimigo

    using UnityEngine;

public class EnemyHealth5 : MonoBehaviour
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

### Ataque do Inimigo

    using UnityEngine;

public class EnemyAttack5 : MonoBehaviour
{
    public int damage = 20;

    void OnCollisionEnter2D(Collision2D collision)
    {
        if (collision.gameObject.CompareTag("Player"))
        {
            PlayerHealth5 playerHealth = collision.gameObject.GetComponent<PlayerHealth5>();
            if (playerHealth != null)
            {
                playerHealth.TakeDamage(damage);
            }
        }
    }
}

### Ataque do Jogador

    using UnityEngine;

public class PlayerAttack5 : MonoBehaviour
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
            enemy.GetComponent<EnemyHealth5>().TakeDamage(attackDamage);
        }
    }

    void OnDrawGizmosSelected()
    {
        if (attackPoint == null)
            return;

        Gizmos.DrawWireSphere(attackPoint.position, attackRange);
    }
}

### Vida do Jogador

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;
    using UnityEngine.SceneManagement; // Importa a biblioteca necessária para carregar e reiniciar cenas

public class PlayerHealth5 : MonoBehaviour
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

### Movimentação do Jogador

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;

public class PlayerMovement5 : MonoBehaviour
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

### Troca de Cena

using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement; // Necessário para carregar cenas

public class SceneChangerOnDestroy5 : MonoBehaviour
{
    public GameObject alineia;  // Referência ao GameObject "Alineia"
    public string sceneName = "Patio";  // Nome da cena que será carregada

    void Update()
    {
        // Verifica se o objeto "Alineia" foi destruído
        if (alineia == null)
        {
            ChangeScene();  // Chama a função para mudar de cena
        }
    }

    // Função que troca para a cena Patio
    void ChangeScene()
    {
        SceneManager.LoadScene(sceneName);
    }
}

### Script da música

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class AudioLoop5 : MonoBehaviour
{
    public AudioClip audioClip;  // Referência ao arquivo de Audio
    private AudioSource audioSource;  // Referência ao componente AudioSource

    void Start()
    {
        // Adiciona o componente AudioSource se não existir
        audioSource = gameObject.AddComponent<AudioSource>();

        // Atribui o Audio ao AudioSource
        audioSource.clip = audioClip;

        // Certifica-se de que o Audio será reproduzido em loop
        audioSource.loop = true;

        // Toca o Audio
        audioSource.Play();
    }
}

## Cena do Patio

### Movimentação do Jogador

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class PlayerMovement5 : MonoBehaviour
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

public class PlayerHealth5 : MonoBehaviour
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

public class PlayerAttack5 : MonoBehaviour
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
            enemy.GetComponent<EnemyHealth5>().TakeDamage(attackDamage);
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

using UnityEngine;

public class EnemyHealth5 : MonoBehaviour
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

public class EnemyAttack5 : MonoBehaviour
{
    public int damage = 20;

    void OnCollisionEnter2D(Collision2D collision)
    {
        if (collision.gameObject.CompareTag("Player"))
        {
            PlayerHealth5 playerHealth = collision.gameObject.GetComponent<PlayerHealth5>();
            if (playerHealth != null)
            {
                playerHealth.TakeDamage(damage);
            }
        }
    }
}