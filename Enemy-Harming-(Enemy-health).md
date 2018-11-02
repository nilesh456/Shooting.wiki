public int startingHealth = 100;
public int currentHealth;
public float sinkSpeed = 2.5f;             
// how fast the enemy will be sinking in the ground.
public int scoreValue = 10;                
// to display the score of the enemy when dead.
public AudioClip deathClip;

Animator anim;
AudioSource enemyAudio;
ParticleSystem hitParticles;
CapsuleCollider capsuleCollider;
bool isDead;
bool isSinking;

void Awake ()
{
  anim = GetComponent<Animator>();
  enemyAudio = GetComponent<AudioSource>();
  hitParticles = GetComponentInChildren<ParticleSystem>();            // to find the component in the child objects.
  capsuleCollider = getComponent<CapsuleCollider>();

  currentHealth = startingHealth ();
}

void Update ()
{
  if (isSinking)
  {
    transform.translate (-Vector3.up * sinkSpeed * Time.deltaTime);              
// moving the object in -ve down direction at the speed if sinkSpeed as frame rate.
// translate is used so that there would be no realation b/w the physics.
  }
}

public void TakeDamage (int amount, Vector3 hitPoints)    
// we are going to use the hitpoint for the partical system to know about the enemy where it has been dead to fluf out.
{ 
  if (isDead)                                       
// if the enemy is dead then we are just return the function and doing nothing else.
  return;
  enemyAudio.Play ();
  currentHealth -= amount; 
  hitParticles.transform.position = hitPoints;       
// we are finding the partical system and move it to the hitpoint where the enemy is dead.
  hitParticles.Play ();
  if (currentHealth <= 0)
  {
    Death ();
  }
}

void Death ()
{
  isDead = true;
  capsuleCollider.isTrigger = true;
  anim.SetTrigger ("Dead");
  enemyAudio.clip = deathClip;
  enemyAudio.Play ();
} 

public void StartSinking ()        
// we never called it because its an animation event.
{
  GetComponent <NavMeshAgent>().enabled = false;         
// in this the navmeshagent is the component that we are disabling not the whole game object.
  GetComponent<RigidBody>().isKinematic = true;          
// in unity if we move a collider it will recalculate all the geometry because its been changed. 
// then if we have kinematic body then it will ignore it. 
  isSinking = true;
  Destroy (gameObject, 2f)
}