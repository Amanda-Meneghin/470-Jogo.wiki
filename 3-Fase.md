Fase 3: A terceira fase se passará no Mosteiro de São Bento, onde terá um ambiente mais sombrio com insetos mutantes assustadores. Os animais que utilizaremos serão o Mosca, a Sanguessuga e a Centopeia, sendo o Mosca o mini boss da fase. A música que incluiremos nesta fase será 'Catedrais em Chamas' do Plastique Noir. Essa música foi escolhida para se adequar ao ambiente religioso corrompido do mosteiro e faz uma analogia às chamas sobre a catedral, criando uma atmosfera ainda mais sinistra e intensa para a jogabilidade.


## Feito Pelos Membros
### Erick Felipe Mendes Galvez
### Arthur Victor Souza Mascate 

## Link Do Drive para Clonar.

https://drive.google.com/file/d/1CNASDfkcDaCMhRF1oMF2eLQHLpFZmyMW/view?usp=sharing

## Link Do Projeto Funcionando.

https://youtu.be/lU5y5rB1Pio

## Protagonista 

Utilizamos um asset para a movimentação do personagem.

![WhatsApp Image 2024-06-16 at 12 03 04](https://github.com/Amanda-Meneghin/470-Jogo/assets/128325280/df820c5a-b776-43f2-9d6f-72528bfb4a4a)

## Personagens

### Centopeia Sentinela

![IMG_20240517_105716_117_LL (1).jpg](https://github.com/Amanda-Meneghin/470-Jogo/assets/128982469/4fa09877-8306-4c8a-a5e4-514f476858e0)

A Centopeia Sentinela é a guardiã imponente da entrada do Mosteiro de São Bento. Sua presença é tanto uma barreira física quanto um desafio psicológico para qualquer intruso que se aproxime. Com um comportamento meticuloso e protetor, ela é um obstáculo formidável para o protagonista.

Diligente e Vigilante: A Centopeia Sentinela é extremamente diligente em sua função de guardiã. Ela patrulha incansavelmente a entrada do mosteiro, sempre atenta a qualquer movimento ou som que possa indicar a presença de intrusos. Sua vigilância é infalível, e ela raramente é pega de surpresa.

"Prepare-se para enfrentar a verdadeira guardiã do mosteiro."

"Nenhum intruso passará enquanto eu estiver aqui."

### Script Sentopeia Sentinela

Foi Criado o Script TiroSentinela
Este este script implementa um sistema de tiro automático em uma sentinela, que atira em intervalos regulares na direção do jogador.

Segue codigo comentado

public class Tirosentinela : MonoBehaviour
{
    // Prefab do projétil que será instanciado
    public GameObject projectilePrefab;
    
    // Intervalo de tempo (em segundos) entre cada tiro
    public float fireRate = 2.0f;
    
    // Velocidade do projétil
    public float projectileSpeed = 10.0f;
    
    // Ponto de origem do projétil (posição e rotação)
    public Transform firePoint;

    // Referência ao jogador
    private Transform player;
    
    // Tempo para o próximo tiro
    private float nextFireTime = 0f;

    // Método Start é chamado uma vez quando o script é ativado
    void Start()
    {
        // Encontrar o jogador pelo tag "Player"
        GameObject playerObject = GameObject.FindGameObjectWithTag("Player");
        if (playerObject != null)
        {
            // Se o jogador for encontrado, obter sua transformação
            player = playerObject.transform;
        }
    }

    // Método Update é chamado uma vez por frame
    void Update()
    {
        // Verificar se o jogador foi encontrado e se é hora de atirar
        if (player != null && Time.time > nextFireTime)
        {
            // Chamar o método para atirar o projétil
            FireProjectile();
            
            // Atualizar o tempo para o próximo tiro
            nextFireTime = Time.time + fireRate;
        }
    }

    // Método para instanciar e disparar o projétil
    void FireProjectile()
    {
        // Criar o projétil na posição e rotação do ponto de tiro
        GameObject projectile = Instantiate(projectilePrefab, firePoint.position, firePoint.rotation);

        // Obter o componente Rigidbody do projétil para aplicar física
        Rigidbody rb = projectile.GetComponent<Rigidbody>();
        if (rb != null)
        {
            // Calcular a direção do projétil em direção ao jogador
            Vector3 direction = (player.position - firePoint.position).normalized;

            // Definir a velocidade do projétil na direção do jogador
            rb.velocity = direction * projectileSpeed;

            // Destruir o projétil após 5 segundos para não ocupar memória indefinidamente
            Destroy(projectile, 5.0f);
        }
        else
        {
            // Exibir um erro no console se o projétil não tiver um componente Rigidbody
            Debug.LogError("O prefab do projétil não tem um componente Rigidbody anexado.");
        }
    }
}


### Sanguessugas do Foso

![IMG_20240517_105727_267_LL (1).jpg](https://github.com/Amanda-Meneghin/470-Jogo/assets/128982469/c3dc08cf-7182-4275-8d6d-09a8f323928e)

As Sanguessugas do Foso são criaturas sinistras e implacáveis que habitam as águas escuras ao redor do Mosteiro de São Bento. Com um comportamento predatório e uma lealdade cega a Beelze, elas representam um perigo constante para qualquer intruso que tente atravessar o foso.

Vorazes e Insaciáveis: As Sanguessugas do Foso têm uma fome insaciável. Elas estão sempre à procura de sangue fresco e atacam qualquer ser vivo que entre em seu domínio. Sua voracidade as torna extremamente perigosas, pois não hesitam em atacar em massa para saciar sua fome.

"Atravessar o foso é uma sentença de morte, selada pelo beijo frio das sanguessugas."

"As águas escuras escondem predadores famintos, prontos para drenar a vida dos incautos."

### Script Sanguessugas do Foso
Este este script implementa um sistema de movimentacao automatica nas Sanguessugas do Foso.

Segue codigo comentado

public class MoveCube : MonoBehaviour
{
    // Velocidade de movimento do cubo
    public float speed = 2.0f; 
    
    // Distância de movimento para cada lado
    public float distance = 3.0f; 

    // Posição inicial do cubo
    private Vector3 startPos;
    
    // Indica se o cubo está se movendo para a direita
    private bool movingRight = true;

    // Método Start é chamado uma vez quando o script é ativado
    void Start()
    {
        // Salva a posição inicial do cubo
        startPos = transform.position;
    }

    // Método Update é chamado uma vez por frame
    void Update()
    {
        // Calcula a nova posição alvo com base na direção atual de movimento
        Vector3 targetPos = startPos + (movingRight ? Vector3.right : Vector3.left) * distance;

        // Move o cubo em direção à posição alvo
        transform.position = Vector3.MoveTowards(transform.position, targetPos, speed * Time.deltaTime);

        // Verifica se o cubo chegou perto o suficiente da posição alvo
        if (Vector3.Distance(transform.position, targetPos) < 0.01f)
        {
            // Inverte a direção de movimento
            movingRight = !movingRight;
        }
    }
}



### Bluelze, A Mosca

![IMG_20240517_105723_640_LL (1).jpg](https://github.com/Amanda-Meneghin/470-Jogo/assets/128982469/2ae9f77e-c8fe-46e3-8eeb-118ebcd085bf)
![IMG_20240517_105720_344_LL (1).jpg](https://github.com/Amanda-Meneghin/470-Jogo/assets/128982469/8d71eb3e-ec78-4224-9ad3-8c1aca86c1d7)

Bluelze é um mutante que lidera um enxame de moscas e serve como o chefe da terceira fase do jogo, localizada no Mosteiro de São Bento. Ele tem uma presença aterrorizante e uma personalidade que combina fanatismo religioso, crueldade e astúcia.

Fanático e Religioso: Beelze tem um fervor religioso distorcido, vendo-se como uma espécie de profeta ou líder espiritual para seu enxame. Ele acredita que seu propósito divino é purgar os intrusos do mosteiro e proteger o local sagrado. Seus discursos são carregados de referências religiosas e fervor.

"Vocês ousam profanar este santuário? Serão purificados pela fúria do enxame!"

"Eu sou o escolhido, o líder divino deste lugar sagrado. Preparem-se para o julgamento!"

### Script Bluelze 

MultiplicacaoPerseguicao

Este script em Unity multiplica objetos seguindo o jogador e os movimentando em sua direção.

public class MultiplicacaoPerseguicao : MonoBehaviour
{
    // Prefab do objeto a ser multiplicado
    public GameObject objectPrefab;

    // Intervalo entre as duplicações dos objetos
    public float spawnRate = 5.0f;

    // Velocidade de movimento dos objetos multiplicados
    public float moveSpeed = 5.0f;

    // Referência ao jogador
    private Transform player;

    // Método Start é chamado uma vez quando o script é ativado
    void Start()
    {
        // Encontra o jogador pelo tag "Player"
        GameObject playerObject = GameObject.FindGameObjectWithTag("Player");
        if (playerObject != null)
        {
            player = playerObject.transform;
        }

        // Inicia a rotina de multiplicação de objetos
        StartCoroutine(MultiplyObjects());
    }

    // Método Update é chamado uma vez por frame
    void Update()
    {
        // Obtém todos os objetos com a tag "Follower"
        GameObject[] objects = GameObject.FindGameObjectsWithTag("Follower");
        foreach (GameObject obj in objects)
        {
            // Verifica se o jogador foi encontrado
            if (player != null)
            {
                // Calcula a direção em direção ao jogador
                Vector3 direction = (player.position - obj.transform.position).normalized;

                // Move o objeto na direção do jogador com a velocidade especificada
                obj.transform.position += direction * moveSpeed * Time.deltaTime;
            }
        }
    }

    // Corotina para multiplicar objetos em intervalos regulares
    IEnumerator MultiplyObjects()
    {
        while (true)
        {
            // Espera pelo intervalo especificado antes de instanciar um novo objeto
            yield return new WaitForSeconds(spawnRate);

            // Instancia um novo objeto com base no prefab definido
            GameObject newObject = Instantiate(objectPrefab, transform.position, transform.rotation);

            // Define a tag do novo objeto como "Follower"
            newObject.tag = "Follower";
        }
    }
}


## Cenario

![IMG_20240519_214114_542_LL.jpg](https://github.com/Amanda-Meneghin/470-Jogo/assets/128982469/1330bf70-682f-4bcf-9c21-d9a213d49ee3)

 Mosteiro de são bento um missa linda, que esconde bichos sombrios, história macabra e que nem todo enviado por jesus é uma pessoa boa.

## Montagem Do Cenario.

Utilizamos os seguintes assets para a ambientação e cenário

![WhatsApp Image 2024-06-16 at 12 05 21](https://github.com/Amanda-Meneghin/470-Jogo/assets/128325280/a5aa1184-584a-45e3-ae18-ac95ed64fd11)

![WhatsApp Image 2024-06-16 at 12 05 04](https://github.com/Amanda-Meneghin/470-Jogo/assets/128325280/160313cb-965f-4ee0-81a6-f3efa173253d)

![WhatsApp Image 2024-06-16 at 12 03 13](https://github.com/Amanda-Meneghin/470-Jogo/assets/128325280/a2065a9f-a610-4140-ab7c-f773930c8ced)

![WhatsApp Image 2024-06-16 at 12 04 52](https://github.com/Amanda-Meneghin/470-Jogo/assets/128325280/bc9af54c-b6be-4a5b-bcf9-8cc6cec82478)

![WhatsApp Image 2024-06-16 at 12 03 42](https://github.com/Amanda-Meneghin/470-Jogo/assets/128325280/48bd8f6c-5c22-4545-b571-a878b7e02b14)

![WhatsApp Image 2024-06-16 at 12 03 32](https://github.com/Amanda-Meneghin/470-Jogo/assets/128325280/dd5b9232-d942-4520-8426-9cdf5adbf4ba)

![WhatsApp Image 2024-06-16 at 12 03 24](https://github.com/Amanda-Meneghin/470-Jogo/assets/128325280/e41d8301-d1d4-4b45-acdf-20a8ffc94e5f)

![WhatsApp Image 2024-06-16 at 12 04 38](https://github.com/Amanda-Meneghin/470-Jogo/assets/128325280/4ba55b20-f67f-4872-bd3a-699b768d69f1)

## Paleta De Cores 

* Centopéia será representada pela cor vermelha escura, uma cor atraente porém de alerta e demonstrar que nem todos que pregam são boas pessoas, pois vermelho seria a cor do pecado.
* Sanguessuga será representada por preto e roxo, algo sobrenatural, e que também faz a apologia ao mal e a hipocrisia do dízimo
* Mosca, o Boss forte será representado por preto e cinza, e suas larvas serão amarelas. Para conduzir com alerta ao jogador e por eles serem sagrados e entidades divinas para a igreja.
* A igreja terá sua ambientação mórbida, com cores neutras e frias, representado o terror e suspense que nessa fase aguarda.

## Mecanicas que seram Adicionadas

Serão adicionadas mecânicas de morte para o personagem, incluindo uma barra de vida visível na tela, além de uma forma de derrotar os chefes.

## Jogabilidade

As Sanguessugas iram grudar no protagonista drenando sua vida podendo ser tiradas do protagonista com o dash ou sendo mortas, A centopeia terá movimentos erráticos podem paralisar o protagonista além de poder atacar com suas patas e por fim o Bluelze ficara parindo outras moscas para atacar o protagonista podendo ser morto para eliminar o enxame inteiro. 

### Scripts Padrões

## Script Troca de cena

using UnityEngine;

using UnityEngine.SceneManagement;  // Necessário para carregar cenas

public class SceneChangerOnDestroy : MonoBehaviour

    public GameObject mosquinha;  // Referência ao gameObject "Mosquinha"
    public string sceneName = "ceasa";  // Nome da cena que será carregada

    void Update()
    {
        // Verifica se o objeto "Mosquinha" foi destruído
        if (mosquinha == null)
        {
            ChangeScene();  // Chama a função para mudar de cena
        }
    }

    // Função que troca para a cena Ceasa
    void ChangeScene()
    {
        SceneManager.LoadScene(sceneName);
    }

## Script Ataque do player 

using UnityEngine;

public class PlayerAttack : MonoBehaviour

{
    public int attackDamage = 20; // Dano que o ataque do jogador causa

    public float attackRange = 10f; // Distância do ataque do jogador

    public LayerMask inimigo; // Camada do inimigo

    void Update()
    {
        // Se o jogador apertar o botão de ataque (botão esquerdo do mouse, por exemplo)
        if (Input.GetButtonDown("Fire1"))
        {
            Attack();
                    }
    }

    void Attack()
    {
        // Raio lançado da posição do jogador para frente, simulando o ataque

        RaycastHit hit;

        Ray ray = Camera.main.ScreenPointToRay(Input.mousePosition);

        //  if (Physics.Raycast(transform.position, transform.forward, out hit, attackRange, inimigo))

        if (Physics.Raycast(ray,out  hit, attackRange,inimigo))
        {
            // Verifica se o inimigo foi atingido

            EnemyHealth enemyHealth = hit.collider.GetComponent<EnemyHealth>();

            Debug.DrawRay(transform.position, transform.forward, Color.green);

            if (enemyHealth != null)
            {
                // Causa dano ao inimigo
                enemyHealth.TakeDamage(attackDamage);
                Debug.Log("Inimigo atacado!");
            }
        }
        else
        {
            Debug.Log("Nenhum inimigo no alcance do ataque.");
        }
    }

## Script Vida player

using UnityEngine.SceneManagement; // Necessário para recarregar a cena

public class PlayerHealth : MonoBehaviour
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

    // Método para matar o jogador
    void Die()
    {
        Debug.Log("O jogador morreu!");
        // Reinicia a fase após 2 segundos da morte do jogador
        Invoke("RestartLevel", 2f);
    }

    // Método para reiniciar a fase
    void RestartLevel()
    {
        // Recarrega a cena atual
        SceneManager.LoadScene(SceneManager.GetActiveScene().name);
    }

    // Detecta colisão com objetos
    void OnCollisionEnter(Collision collision)
    {
        // Verifica se o objeto com o qual o player colidiu tem a tag "bolamosca".
        if (collision.gameObject.CompareTag("bolamosca"))
        {
            TakeDamage(10); // Causa 10 de dano ao jogador

            // Destrói o objeto com a tag "bolamosca" após a colisão
            Destroy(collision.gameObject);
        }
    }

## Script para tocar as musicas do jogo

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
## Script Vida inimigo

using UnityEngine;

public class EnemyHealth : MonoBehaviour
{
    public int maxHealth = 50;  // Vida máxima do inimigo
    private int currentHealth;  // Vida atual do inimigo

    
    void Start()
    {
        // Inicializa a vida do inimigo com a vida máxima
        currentHealth = maxHealth;
    }

    // Função chamada para o inimigo receber dano
    public void TakeDamage(int damageAmount)
    {
        currentHealth -= damageAmount;
        Debug.Log(gameObject.name + " recebeu " + damageAmount + " de dano. Vida atual: " + currentHealth);

        // Se a vida cair a 0 ou menos, o inimigo morre
        if (currentHealth <= 0)
        {
            Die();
        }
    }

    // Função chamada quando o inimigo morre
    void Die()
    {
        Debug.Log(gameObject.name + " morreu!");

        // Destrói o objeto inimigo
        Destroy(gameObject);
    }




