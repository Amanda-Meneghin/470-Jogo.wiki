Fase 1: A primeira fase se passará na Nascente do rio Tietê, onde será localizada a vila onde nosso personagem nasceu e foi criado. Os animais que utilizaremos serão, a rã escavadeira e uma capivara, sendo o jacaré um mini chefe da fase. A música que iremos incluir nesta fase será 'Rios sem Margens' de Miguel Sanches. Essa música foi escolhida por ser calma, ideal para uma fase que funcione basicamente como um tutorial do jogo.

## Personagens
Na parte inicial até o meio do jogo, optamos por deixar as paletas de cores dos personagens condizentes com a realidade. Por isso, as cores usadas nos animais são as mesmas que eles têm na natureza.

### Jaca, o jacaré
![4bbec661-c6b4-497f-abcf-aa38e4a9adcd](https://github.com/Amanda-Meneghin/470-Jogo/assets/127865406/5b1d07b4-337b-4be4-8f71-69a2803303ae)

![sprite_6](https://github.com/user-attachments/assets/5c1e1f4c-b354-4cd3-8fc5-044fb0dc618b)

Jaca é um jacaré humanoide imponente que serve como o chefe da fase inicial do jogo, que se passa na nascente do Rio Tietê. Ele é um personagem carismático e aterrorizante, cuja presença marca o primeiro grande desafio para os jogadores.

Astuto e Estratégico: Jaca é extremamente inteligente e conhecido por sua habilidade em elaborar planos complexos e eficazes. Ele conhece cada centímetro da nascente do Rio Tietê e usa esse conhecimento para armar emboscadas e criar obstáculos para os jogadores.

"Conheço cada pedra e correnteza deste rio. Você não tem para onde correr."

### rã escavadeira
![867b1b75-4449-488c-8286-0ccb7ba4e080](https://github.com/Amanda-Meneghin/470-Jogo/assets/127865406/038f4ca6-84b8-4693-ab7f-925380d8ad93)

![sprite_0](https://github.com/user-attachments/assets/9783b6db-bfea-475e-86c0-154e589df2a9)

As Rãs Escavadeiras são um grupo de rãs humanoides, ferozmente leais a Jaca, que servem como seus principais subordinados e operários na nascente do Rio Tietê. Elas desempenham um papel crucial na defesa do território e na execução dos planos de Jaca.

Diligentes e Trabalhadoras: As Ras Escavadeiras são incansáveis e dedicadas. Elas têm uma forte ética de trabalho e são conhecidas por sua habilidade em cavar e escavar terrenos difíceis, criando túneis e armadilhas que protegem a base de Jaca. Nada as detém quando têm uma tarefa a cumprir.

"Ninguém passa por aqui sem enfrentar nossas armadilhas!"

"Rápido, escavem!"

### Cap, a capivara
![608fbd64-050e-4527-b7b5-52181c723af2](https://github.com/Amanda-Meneghin/470-Jogo/assets/127865406/3ec2a2db-62da-42b9-8c0a-d99ee27875fb)

![sprite_0](https://github.com/user-attachments/assets/be32dc88-15fe-4d43-915a-b58deda2ab82)

Cap é uma capivara sábia e amigável que se torna uma aliada valiosa para o protagonista do jogo. Sua personalidade combina características de lealdade, inteligência e bondade, tornando-a um companheiro confiável e essencial durante a aventura.

Sábia e Conhecedora: Cap tem um vasto conhecimento sobre o ecossistema do Rio Tietê e seus arredores. Ela conhece bem as plantas, os animais, e os segredos das águas e florestas, oferecendo conselhos úteis e estratégias para o protagonista superar os desafios.

"Cada problema tem sua solução, e cada caminho difícil leva a um destino melhor."

## Cenário 

Para a fase 1, a escolha do azul para a nascente representa serenidade e bege para a areia para manter uma harmonia representando calma, trazendo uma atmosfera relaxante, e opor fim o vermelho nas casas da vila trazendo uma vivacidade.

![Fase 1](https://github.com/Amanda-Meneghin/470-Jogo/assets/127872372/85d39fdd-91ad-426b-b39d-86d1a125dc43)

![Cena-1](https://github.com/user-attachments/assets/f0f0b21d-6efa-40af-82fa-11e100bd92b0)

## Assets usados

![Assets1](https://github.com/user-attachments/assets/ed735b67-fa28-4070-a654-f527e66440a7)

## Jogabilidade

A capivara será nossa aliada ajudando a enfrentar os inimigos, o primeiro inimigos será um exercito de rãs escavadeiras que  iram atacar o protagonista batendo nele com sua pata, depois o jacaré que irá atacar com com sua boca dando mordidas.

## Link do Drive
- [Fase 1](https://drive.google.com/file/d/1d9L_s76NRZ5EMrwRgL1Hwwxlu3-eEVV7/view?usp=drive_link)

## Link do vídeo
- [Cena1](https://youtu.be/Y3lMpQTpYkk?si=j0dQIWVXpQYSFTYY)

## Códigos 

### Vida do personagem

    void Start()
    {
        // Ao iniciar o jogo, a vida do player é cheia
        currentHealth = maxHealth;
    }

    // Método para causar dano ao jogador
    public void Takeda Magé(int damage)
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
        // Aqui você pode implementar o que acontece quando o jogador morre, como reiniciar o jogo ou exibir uma tela de Game Over
    }

### Ataque do Jogador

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
            enemy.GetComponent<EnemyHealth>().TakeDamage(attackDamage);
        }
    }

    void OnDrawGizmosSelected()
    {
        if (attackPoint == null)
            return;

        Gizmos.DrawWireSphere(attackPoint.position, attackRange);
    }

### Movimento do Inimigo

    void Update()
    {
        Move();
    }

    void Move()
    {
        if (waypoints.Length == 0)
            return;

        transform.position = Vector2.MoveTowards(transform.position, waypoints[waypointIndex].position, speed * Time.deltaTime);

        if (Vector2.Distance(transform.position, waypoints[waypointIndex].position) < 0.1f)
        {
            waypointIndex = (waypointIndex + 1) % waypoints.Length;
        }
    }

### Ataque do Inimigo

    void OnCollisionEnter2D(Collision2D collision)
    {
        if (collision.gameObject.CompareTag("Player"))
        {
            PlayerHealth playerHealth = collision.gameObject.GetComponent<PlayerHealth>();
            if (playerHealth != null)
            {
                playerHealth.TakeDamage(damage);
            }
        }
    }

### Vida do Inimigo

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

### Movimentação do Personagem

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

## Troca de Cena


## Script da música

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class AudioLoop : MonoBehaviour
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