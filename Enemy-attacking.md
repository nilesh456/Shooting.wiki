in (EnemyAttack.cs)
public float timeBetweenAttacks = 0.5f                 
// amount of time b/w each of the attacks.
public int attackDamage = 10;                          
// how much damage does the enemy will do to the player.

Animator anim;
GameObject player;
PlayerHealth playerHealth;
bool playerInRange;
float timer;                                           
// to keep everything in sink whether the enemy is attaking to fast of too slow.

void Awake ()
{
  player = GameObject.FindObjectWithTag("Player");                    
// which is going to locate the player for us and store the refernce in awake fun to limit it's call evevrytime.
  playerHealth = player.GetComponent<PlayerHealth>();                 
// then we use the player object we have just found and pull out the the health script from it to take a reference from it.
  anim = GetComponent<Animator>();
}

Void OnTriggerEnter (Collider other)                           
// the trigger we have set for the player using sphere collider call this function everytime when he get hit by the trigger.
// other is whatever the collider is it have been collided with.
{
  if (other.gameObject == player)                              
// in this we are making sure that it is the player we are colliding with everytime.
  {
    PlayerInRange = true;
  }
}

void OnTriggerExit (Collider other)                           
// it tells that something is in the trigger and now has been exit from the collider.
{
  if (other.gameObject == player)                              
  {
    PlayerInRange = false;
  }
}

void Update ()
{
  timer += Time.deltaTime;                
// firstly we will get how much time has occured by accumulating this time inside timer.
// everytime update runs timer gets a little bit bigger which represents how much time has occured.  
  if (timer >= timeBetweenAttacks && playerInRange)                
// then we are going to check that if the time b/w attack is long enough and the player is in range then we are going to attack the player.
  {
    Attack ();
  }
  if (playerHealth.currentHealth <= 0)
  {
    anim.SetTrigger ("PlayerDead")
  }
}

void Attack ()
{
  timer = 0f;              
// now we are attaking so we set the timer back to zero.
  if (playerHealth.currentHealth > 0)
  {
    playerHealth.TakeDamage (attackDamage)
  }
}
