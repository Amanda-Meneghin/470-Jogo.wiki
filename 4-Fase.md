Fase 4: A quarta fase se passará no Ceasa, onde será um ambiente deserto com algumas mecânicas de água, lembrando um pouco o Velho Oeste. Os animais que utilizaremos serão o Muriqui do Norte, o Mico-leão-dourado e o Bugio, sendo o Mico-leão-dourado o mini boss da fase. A música que incluiremos nesta fase será 'A Morte do Vaqueiro'. Essa música foi escolhida para se adequar ao ambiente seco e árido do Ceasa, criando uma atmosfera que remete ao cenário desafiador e perigoso que os jogadores enfrentam.


## Feito Pelos Membros
### Erick Felipe Mendes Galvez
### Kaua De Castro Barbara Fernandes


## Personagens

### Marcelo, o Moriqui Traiçoeiro

![IMG_20240517_105655_628 (1) (1).jpg](https://github.com/Amanda-Meneghin/470-Jogo/assets/128982469/05d10207-9c07-438d-9ce2-dc7c0b827ea0)

Marcelo é um moriqui do norte que se apresenta como um aliado em potencial para o jogador, mas na verdade é um traidor que pretende entregá-los a Leandro, o Mico-Leão Dourado. Sua personalidade é astuta, manipuladora e cheia de ressentimento.

Astuto e Manipulador: Marcelo é extremamente astuto e habilidoso em manipular os outros para seu próprio benefício. Ele usa sua aparência inocente e sua história comovente para ganhar a confiança do jogador, enquanto secretamente elabora planos para traí-los.

"Você precisa de alguém como eu ao seu lado, alguém que conhece os segredos deste lugar."

"Desculpe, mas negócios são negócios. Eu não posso arriscar minha própria pele por você."

### Bruno, o Bugio

![IMG_20240517_105655_628 (1) (2).jpg](https://github.com/Amanda-Meneghin/470-Jogo/assets/128982469/605801f6-37b8-4064-be48-883a46de7c6f)

Bruno é um bugio que serve como um dos subordinados mais maltratados e temidos por Leandro, o Mico-Leão Dourado. Sua personalidade reflete uma mistura de medo, submissão e uma necessidade desesperada de sobrevivência em um ambiente dominado pelo tirano e ele tambem submete seus filhotes a obedecer as ordens de Leandro.

Aterrorizado e Submisso: Bruno vive em constante medo da ira de Leandro. Ele aprendeu que desafiar ou desobedecer seu líder resulta em punições severas, então ele se submete obedientemente às ordens de Leandro para evitar sofrer consequências ainda piores.

"Eu faço o que ele diz... Por favor, não me machuque..."

"Tudo o que eu quero é sobreviver... Mesmo que seja apenas por mais um dia..."

###  Leandro, o Mico-Leão Dourado

![IMG_20240517_105655_628 (1) (3).jpg](https://github.com/Amanda-Meneghin/470-Jogo/assets/128982469/a9890720-dbc0-4811-89d0-cf38e8eae247)

Leandro, o Mico-Leão Dourado, é o temível chefe da quarta fase do jogo, que se passa no ambiente árido e velho oeste do Ceasa. Ele é um líder cruel e calculista, que exerce seu poder sobre os outros macacos através do medo e da intimidação, além de usar uma poderosa bazuca como arma.

Tirânico e Autoritário: Leandro é um líder tirânico que governa com punho de ferro. Ele exige obediência absoluta de seus subordinados e não tolera desafios à sua autoridade. Sua presença inspira medo e submissão em todos os macacos ao seu redor.

"O medo é minha arma mais poderosa. Veja como todos se curvam diante de mim!"

## Cenario

![IMG_20240519_214059_014_LL (1).jpg](https://github.com/Amanda-Meneghin/470-Jogo/assets/128982469/a85f83e5-52a3-4b92-875a-0399e759447b)

Ceasa, um dos lugares mais movimentados de São Paulo..ficou vazio e abandonado? O que rolou aqui?

## Paleta de cores
* Moriqui será representado como marrom por significar companheirismo aos outros, mesmo sendo uma casca grossa ele é leal aos seus amigos.
* Bugio sua cor será mais marrom escuro com algumas pelagens claras, igualmente o Moriqui, representado lealdade e devoção, mas também será mesmo que podemos confiar nesse primata?
* Mico Leão Dourado, além de sua pelagem ser laranja com um dourado, ele representa a liderança e a superioridade entre eles, sua cor se destaca dos padrões marrons dos demais
* Ceasa será dominado por cores quentes e neutras, representando um pouco a seca, e até o velho peste e o um vazio ilimitado em um dos lugares que já foi mais movimentado de São Paulo 

## Jogabilidade

Marcelo fingira ser um aliado para levar o Protagonista para Bruno executar ele, Bruno terá um exercito de bugios que atacaram o protagonista com paus e pedras e na batalha contra o Leandro o protagonista terá que desviar de ataques explosivos e atacar Leandro a distancia.

# Codigos

## Script Ataque bugio

using UnityEngine;

public class EnemyAttack : MonoBehaviour
{
    public float attackRange = 2f;  // Distância máxima para atacar o jogador
    public float attackCooldown = 5f; // Tempo entre os ataques
    public int damage = 10; // Dano causado pelo inimigo
    private bool canAttack = false; // Controle se o inimigo pode atacar
    private float nextAttackTime = 0f; // Quando o inimigo pode atacar novamente
    private Transform player;  // Referência ao jogador

    void Start()
    {
        // Procura o objeto do jogador pela tag Player
        player = GameObject.FindGameObjectWithTag("Player").transform;
    }

    void Update()
    {
        // Se o inimigo pode atacar, verifica se o jogador está dentro do alcance
        if (canAttack && player != null)
        {
            float distanceToPlayer = Vector3.Distance(transform.position, player.position);

            // Se o jogador estiver dentro do alcance e o cooldown de ataque tiver passado
            if (distanceToPlayer <= attackRange && Time.time >= nextAttackTime)
            {
                AttackPlayer();
                nextAttackTime = Time.time + attackCooldown; // Atualiza o tempo para o próximo ataque
            }
        }
    }

    void AttackPlayer()
    {
        // Aqui você pode implementar a lógica de causar dano no jogador
        Debug.Log("Inimigo atacou o jogador e causou " + damage + " de dano!");
    }

    void OnCollisionEnter(Collision collision)
    {
        // Se o inimigo colidir com o objeto com a tag Escudo, ele pode começar a atacar
        if (collision.gameObject.CompareTag("Escudo"))
        {
            canAttack = true;
            Debug.Log("Inimigo ativado para atacar.");
        }
    }

## Script Seguir personagem bugio

using UnityEngine;

public class EnemyAi : MonoBehaviour
{
    public Transform player; // O jogador que o inimigo vai seguir
    public float speed = 3.0f; // Velocidade do inimigo
    public float attackRange = 1.5f; // Distância mínima para atacar
    private bool isAggressive = false; // Controla se o inimigo deve seguir e atacar

    void Update()
    {
        if (isAggressive)
        {
            FollowAndAttackPlayer();
        }
    }

    void FollowAndAttackPlayer()
    {
        // Calcula a distância entre o inimigo e o jogador
        float distanceToPlayer = Vector3.Distance(transform.position, player.position);

        // Se estiver fora do alcance de ataque, move-se em direção ao jogador
        if (distanceToPlayer > attackRange)
        {
            Vector3 direction = (player.position - transform.position).normalized;
            transform.position += direction * speed * Time.deltaTime;
        }
        else
        {
            // Lógica de ataque 
            AttackPlayer();
        }
    }

    void AttackPlayer()
    {
        Debug.Log("Inimigo está atacando o jogador!");

        // Referência ao PlayerHealth do jogador para causar dano
        PlayerHealth playerHealth = player.GetComponent<PlayerHealth>();

        if (playerHealth != null)
        {
            playerHealth.TakeDamage(20); // Causa 20 de dano ao jogador
        }
    }

    public void BecomeAggressive()
    {
        isAggressive = true;
    }
## Ataque e seguir mico

using UnityEngine;

public class EnemyFollowAttack : MonoBehaviour
{
    public GameObject bugio;           // Referência ao gameObject "Bugio"
    public float followRange = 10f;    // Distância máxima para o inimigo começar a seguir
    public float attackRange = 2f;     // Distância mínima para o inimigo atacar
    public float moveSpeed = 3f;       // Velocidade de movimento do inimigo
    public int attackDamage = 10;   // Dano causado pelo inimigo por ataque
    public float attackCooldown = 1.5f;// Tempo de espera entre ataques

    private Transform player;          // Referência ao transform do jogador
    private bool canFollowPlayer = false;  // Define se o inimigo pode começar a seguir o jogador
    private float lastAttackTime = 0f; // Armazena o tempo do último ataque

    void Start()
    {
        // Encontra o player pela tag
        player = GameObject.FindGameObjectWithTag("Player").transform;

        // Verifica se o Bugio foi atribuído corretamente
        if (bugio == null)
        {
            Debug.LogError("Bugio não atribuído no Inspector.");
        }
    }

    void Update()
    {
        // Verifica se o Bugio foi destruído
        if (bugio == null && !canFollowPlayer)
        {
            canFollowPlayer = true;  // Inimigo pode começar a seguir e atacar o jogador
        }

        // Se pode seguir o player
        if (canFollowPlayer)
        {
            float distanceToPlayer = Vector3.Distance(transform.position, player.position);

            if (distanceToPlayer <= followRange && distanceToPlayer > attackRange)
            {
                FollowPlayer(); // Seguir o jogador
            }
            else if (distanceToPlayer <= attackRange)
            {
                AttackPlayer(); // Atacar o jogador
            }
        }
    }

    // Função para seguir o player
    void FollowPlayer()
    {
        // Movimenta o inimigo em direção ao player
        Vector3 direction = (player.position - transform.position).normalized;
        transform.position += direction * moveSpeed * Time.deltaTime;

        transform.LookAt(player);
    }

    // Função para atacar o player
    void AttackPlayer()
    {
        // Verifica se o tempo de cooldown do ataque passou
        if (Time.time >= lastAttackTime + attackCooldown)
        {
            // Executa o ataque e aplica dano ao jogador
            Debug.Log("Atacando o jogador!");

            // Acessa o script de vida do jogador e aplica dano 
            PlayerHealth playerHealth = player.GetComponent<PlayerHealth>();
            if (playerHealth != null)
            {
                playerHealth.TakeDamage(attackDamage); // Aplica o dano ao jogador
            }

            // Atualiza o tempo do último ataque
            lastAttackTime = Time.time;
        }
    }
## Script movimentaçao moriqui

using UnityEngine;

public class Moriqui : MonoBehaviour
{
    public float speed = 5.0f; // Velocidade de movimento
    public float distance = 9.0f; // Distância de movimento para cada lado

    private Vector3 startPos;
    private bool movingFront = true;
    private bool isStopped = false; // Flag para controlar o movimento

    void Start()
    {
        startPos = transform.position; // Armazena a posição inicial
    }

    void Update()
    {
        startPos = transform.position;
        if (isStopped) return; // Se está parado, não faz nada

        // Calcula a nova posição
        Vector3 targetPos = startPos + (movingFront ? Vector3.forward : Vector3.back) * distance;

        // Move o objeto em direção à posição alvo
        transform.position = Vector3.MoveTowards(transform.position, targetPos, speed * Time.deltaTime);

        // Verifica se o objeto chegou ao destino
        if (Vector3.Distance(transform.position, targetPos) < 0.01f)
        {
            movingFront = !movingFront; // Inverte a direção
        }
    }

    // Detecta a colisão com um objeto com a tag "Finish"
    private void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Finish"))
        {
            isStopped = true; // Para o movimento
        }
    }
