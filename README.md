using UnityEngine;

public class Bullet : MonoBehaviour
{
    [SerializeField] private float force = 500f;
    [SerializeField] private float lifetime = 10f;
    [SerializeField] private AudioClip shotSound;

    private void Start()
    {
        Rigidbody2D rb = GetComponent<Rigidbody2D>();

        rb.AddForce(Vector2.right * force);

        if (shotSound != null)
        {
            AudioSource.PlayClipAtPoint(
                shotSound, transform.position);
        }

        Destroy(gameObject, lifetime);
    }
}
