using UnityEngine;

public class Player : MonoBehaviour
{
    [SerializeField] private float moveForce = 10f;

    private Rigidbody2D rb;

    private void Start()
    {
        rb = GetComponent<Rigidbody2D>();
        transform.position = new Vector3(-7.5f, 0, 0);
    }

    private void FixedUpdate()
    {
        if (GameManager.GameEnded)
            return;

        if (Input.GetKey(KeyCode.UpArrow))
            rb.AddForce(Vector2.up * moveForce);

        if (Input.GetKey(KeyCode.DownArrow))
            rb.AddForce(Vector2.down * moveForce);

        if (Input.GetKey(KeyCode.LeftArrow))
            rb.AddForce(Vector2.left * moveForce);

        if (Input.GetKey(KeyCode.RightArrow))
            rb.AddForce(Vector2.right * moveForce);
    }

    private void LateUpdate()
    {
        if (GameManager.GameEnded)
            return;

        Vector2 pos = rb.position;
        Vector2 vel = rb.velocity;

        if (pos.x <= -7.5f && vel.x < 0)
            vel.x = 0;

        if (pos.x >= 0 && vel.x > 0)
            vel.x = 0;

        if (pos.y <= -4 && vel.y < 0)
            vel.y = 0;

        if (pos.y >= 4 && vel.y > 0)
            vel.y = 0;

        pos.x = Mathf.Clamp(pos.x, -7.5f, 0);
        pos.y = Mathf.Clamp(pos.y, -4f, 4f);

        rb.position = pos;
        rb.velocity = vel;
    }
}
