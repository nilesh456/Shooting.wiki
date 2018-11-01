Transform player;                            
// to find the player position.
UnityEngine.AI.NavMeshAgent nav;             
// to make our enemyb have track of where the player is and follow it.

void Awake ()
{
  player = GameObject.FindGameObjectWithTag ("Player").transform;                 
// we are finding the player with the tag and give the reference about where the player is. 
  nav = GetComponent <UnityEngine.AI.NavMeshAgent> ();
}


void Update ()
{
  nav.SetDestination (player.position);                   
// here the enemy is set to follow the player.
}