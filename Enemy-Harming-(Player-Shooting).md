in (PlayerShooting.cs)
public int damagePerShot = 20;
public float timeBetweenBullets = 0.15f;
public float range = 100f;

float timer;
Ray shootRay;
RayCastHit shootHit;
int shootableMask;
particleSyatem gunParticles;
LineRenderer gunLine;
AudioSource gunAudio;
Light gunLight;
float effectsDisplayTime = 0.2f;

void Awake ()
{
  shootableMask = LayerMask.GetMask ("Shootable")
  gunParticles = GetComponent <ParticleSystem>();
  gunLine = GetComponent<LineRenderer>();
  gunAudio = GetComponent<AudioSource>();
  gunLight = GEtComponent<Light>();
}

void Update ()
{
  timer += Time.deltaTime;
  if (Input.GetButton ("Fire1") && time >= timeBetweenBullets)
  {
    Shoot ();
  }
  if (timer >= timeBetweenBullets * effectsDisplayTime)    
// if the time is more b/w each bullets shot then we are going to disable the effects.
  {
    DisableEffects ();
  }
}

public void DisableEffetcs ()
{
  gunLine.enabled = false;
  gunLight.enabled = false;
}

void Shoot ()
{
  timer = 0f;
  gunAudio.Play ();
  gunLight.enabled = true;
  gunParticles.Stop ();
  gunParticles.Play();
  gunLine.enabled = true; 
  gunLine.SetPosition (0, transform.position);            
// the line renderer have two points which the is the start of the barrel i.e the end point of the gun.
  shootRay.origin = transform.position;                   
// starting position of the ray.
  shootRay.direction = transform.forward;                
// we want our light to go in the Z axis i.e. the forward direction.

  if (Physics.RayCast (shootRay, out shootHit, range, shootableMask))
  {
    EnemyHealth enemyHealth = shoothit.collider.GetComponent<EnemyHealth>();
    if (enemyHealth != null)
    {
      enemyHealth.TakeDamage (damagePerShot, shootHit.point)
    }
    gunLine.SetPosition (1, ShootHit.point);
  }
  else
  {
    gunLine.SetPosition (1, shootRay.Origin + shootRay.direction * range);
  }
}