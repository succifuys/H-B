рusing UnityEngine;
using TMPro;

public class Shooting : MonoBehaviour
{
    [SerializeField] private GameObject bulletPrefab;
    [SerializeField] private Transform muzzle;

    [SerializeField] private int ammo = 1000;
    [SerializeField] private float fireInterval = 0.1f;

    [SerializeField] private TMP_Text ammoText;

    private float nextFireTime = 0f;

    private void Start()
    {
        UpdateAmmo();
    }

    private void Update()
    {
        if (GameManager.GameEnded)
            return;

        if (Input.GetKey(KeyCode.Space)
            && Time.time >= nextFireTime
            && ammo > 0)
        {
            Fire();
        }
    }

    private void Fire()
    {
        Instantiate(
            bulletPrefab,
            muzzle.position,
            Quaternion.identity
        );

        ammo--;

        nextFireTime = Time.time + fireInterval;

        UpdateAmmo();
    }

    private void UpdateAmmo()
    {
        ammoText.text = "Ammo: " + ammo;
    }
}
