in (GameOverManager.cs)
public Playerhealth playerHealth;
public float restartDelay = 5f;             
// how long to take time to restart once the player has died.

animator anim;
float restartTimer;                         
// timer for the restart delay.

void Awake ()
{
  anim = GetComponent<Animator>();
}

void Update ()
{
  if (playerHealth.currentHealth <= 0)
  {
    anim.SetTrigger ("GameOver");
    restartTimer += Time.deltaTime;
    if (restartTimer >= restartDelay)
    {
      Application.LoadLevel (Application.laodedLevel);
    }
  }
}
