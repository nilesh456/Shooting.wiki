public Transform target;                      
// to make sure we follow the camera.
public float  smoothing = 5f;                
// to give camera a little bit of lag.
Vector3 offset;                    
// to store the the offset of camera from the player like the distance b/w them at the start of script.

void Start ()
{
  offset = transform.position - target.position        
// it is the position of the camera at distance of target position.  
}

void FixedUpdate ()
{
  Vector3 targetCamPos = target.position + offset;           
// so we are basically trying to find the psoition of camera.
  transform.position = Vector3.Lerp (transform.position, targetCamPos, smoothing * Time.deltaTime);            
// now we need to move the camera to the position.
// from the camera position to the target position.
// lerp just smoothly move b/w two positions.                                                            
}
