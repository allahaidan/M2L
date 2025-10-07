# M2L
My first real use of GetHup
///////////////////////////
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using static UnityEngine.GraphicsBuffer;

public class SlimeCode : MonoBehaviour
{
    public Transform target;
    public int speed;
    float randomX;
    float randomY;

    void Update()
    {
        transform.position = Vector3.MoveTowards(transform.position, target.position, speed*Time.deltaTime);
        //To look at the target (YES it is AI) 
        Vector3 direction = target.position - transform.position;
        float angleRad = Mathf.Atan2(direction.y, direction.x);
        float angleDeg = angleRad * Mathf.Rad2Deg;
        Quaternion targetRotation = Quaternion.AngleAxis(angleDeg+180, Vector3.forward);
        transform.rotation = targetRotation;

    }
    private void OnTriggerStay2D(Collider2D collision)
    {
        do { randomX = Random.Range(-8f, 8f); } while (Mathf.Abs(randomX - target.position.x) < 4);
        do { randomY = Random.Range(-4f, 4f); } while (Mathf.Abs(randomY - target.position.y) < 1);
        target.position = new Vector3(randomX, randomY, 0);
    }
}
