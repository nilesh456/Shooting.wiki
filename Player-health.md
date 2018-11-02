in (PlayerHealth.cs)
public int startingHealth = 100;
public int currentHealth;
public Slider healthSlider;
public Image damageImage;
Public AudioClip deathClip;
public float flashSpeed = 5f;
public Color flashColor = new Color (1f, 0f, 0f, 0.1f);

Animator anim;
AudioSource playerAudio;
playerMovement playerMovement;
bool isDead;
bool damaged;

void Awake ()
{
  anim = GetComponent<Animator>();
  playerAudio = GetComponent<AudioSource>();
  playerMovement = GetComponent<PlayerMovement>();
  currentHealth = startingHealth;
}

void Update ()
{
  if (damaged)
  {
    damageImage.color = flashColor;            
// if the player has taken tha damage then the damage image will be pop up with red color having 10% opacity.
  }
  else
  {
    damageImage.color = Color.Lerp (damageImage.color, color.clear, flashSpeed * Time.deltaTime);        
// if we are not taking any damage then we will fade it back to the transparent.
// so we are passing the current color i.e. DamageImage.color then the color we want i.e. clear.
// soomthing the transition from the current color to the color we want
  }
  damage = false;
}

public void TakeDamage (int amount)
{
  damage = true;
  currentHealth -= amount;                
// it simply means we are taking the amount of damage and putting it back to the current health.
  healthSlider.value = currentHealth;     
// then we are taking our current health and passes it to the slider. On that the slider will slowly srink as the amount of damage is taken by the player.
  playerAudio.play ();
  if (currentHealth <= 0 && !isDead)      
// here if the player health id below zero our is not dead then we are going to make him in dead state.
  {
    Death ();
  }
}

void Death ()
{
  isDead = true;
  
  anim.SetTrigger ("Die")
  playerAudio.clip = deathClip;
  playerAudio.Play();
  
  playerMovement.enabled = false;           
// here we are restricting the movement of player as he died.
}
