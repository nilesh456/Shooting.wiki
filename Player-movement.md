public float speed = 6f;

Vector3 movement;
Animator animator;
RigidBoby rigidBody;
int floorMask;                  
// the quad used in game scene for floor.
// for storing the raycast into that we only want to hit that floor.
// that we use floorMask stored as int.
float camRayLength = 100f;

void Awake ()                
// same as start function but also called when the script is enable or not.
{
  floorMask = LayerMask.GetMask ("Floor");
  animator = GetComponent<Animator>();
  rigidBody = GetComponent<RigidBody>();
}

void FixedUpdate ()        
// it is a function that unity calls for a phy update.
{
  float h = Input.GetAxisRaw ("Horizontal");           
// raw axis defines only the -ve and +ve axis i.e. (-1, 0, 1)
  float v = Input.GetAxisRaw ("Vertical");

  Move (h, v);
  Turning ();
  Animating (h, v);
}

void Move (float h, float v)
{
  movement.Set (h, 0f, v);     
// we are setting the values of key input from FixedUpdate. 
  movement = movement.noramalized * speed * Time.deltaTime;            
// we are fixing the movement of player at fixed amount by normalized function.
  rigidBody.MovePosition (transform.position + movement);            
// which aloow the palyer to move in a world unit of space
}

// now we want our cahracter to turn and face other side also.
// so in this we are assuming that the camera is the way for us to see.
// We can cast a ray which is single invisible line from camera to floor quad to get a particular point.
// so we are going to use that point so that our character can turn and face where ever the camera is facing.
// so when we are going to turn the mouse position then our character will use that position to turn.

void Turning ()
{
  Ray camRay = Camera.main.ScreenPointToRay (Input.mousePosition);      
// we are creating a ray using main camera that will take a point on the screen and cause the ray from that point forward into the scene.
  RaycastHit floorHit;           
// we need to get back the info of the ray we have just produced.

// now we need to cast the ray we have created.
  if (Physics.Raycast (camRay, out floorHit, camRayLength, floorMask))           
// in this is the ray hit the quad then it will return true otherwise false.
// out is going to get info about this function. 
  {
    Vector3 playerToMouse = floorHit.Point - transform.position;         
// now we need to get the position from the player to where the mouse is hit.
// we have the point that hit the floor and the position the player.
    playerToMouse.y = 0f;     
// we dont want our player to lean below the floor.
    
    Quaternion newRotation = Quaternion.LookRotation(playerToMouse);        
// all rotation are in the z axis is the forward axis so we want playerToMouse vector to forward vector.         
    rigidBody.MoveRotation (newRotation);
  }
}

void Animating (float h, float v)
{
  bool walking = h != 0f || v != 0f;
  animator.SetBool ("IsWalking", walking);
}
