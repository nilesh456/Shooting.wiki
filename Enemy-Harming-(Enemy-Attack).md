in (EnemyAttack.cs)
EnemyHealth enemyHealth;

void Awake ()
{
  enemyHealth = getComponent<EnemyHealth>();
}

void Update ()
{
  timer += Time.deltaTime;
  if(timer >= timeBetweenAttacks && playerInRange && enemyHealth.currentHealth > 0)  
// at this movement we are also checking that if the enemy is not dead also.
  {
    Attack ();
  }
  if(playerHealth.currentHealth <= 0)
  {
    anim.SetTrigger ("PlayerDead");
  }
}