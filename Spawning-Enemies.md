in (EnemyManager.cs)
public PlayerHealth playerHealth;                  
// we are only going to spawn our enemy if the playerhealth is > 0.
public GameObject gameObject;
public float spawnTime = 3f;                       
// time b/w spawning each enemies.
public Transform[] spawnPoints;

void Start ()
{
  InvokeRepeating ("Spawn", spawnTime, spawnTime);      
// it does not need a timer repeatedly.
// at very start we have our position to drop our enemy.
// then we have time to spawn b/w enemies.
// then we have time  b/w each repeat.
}

void Spawn ()
{
  if (playerHealth.currentHealth <= 0);
  {
    return;
  }
  int spawnPointIndex = Random.Range (0, Spawnpoints.Length);          
// to pick a spawn point in random way i.e we can pick any spawn points starting from 0 to the last spawn point.
  Instantiate (enemy, spawnPoints[SpawnPointIndex].position, spawnPoints[spawnPointsIndex].rotation);
// here we are just creating an instance of something. It has 3 property
-- the thing to spawn.
-- where to spawn it.
-- and what rotation it should have when we create it.
}