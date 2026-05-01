<h2>🧩 BƯỚC 1 — Tạo dữ liệu (Config)</h2>
<p>👉 Ta cần mô tả:</p>
<ul>
  <li>HP</li>
  <li>Damage</li>
  <li>Prefab</li>
</ul>

<p>→ dùng <b>ScriptableObject</b></p>

<pre><code>[CreateAssetMenu(menuName = "Game/Enemy Config")]
public class EnemyConfig : ScriptableObject
{
    public GameObject prefab;
    public float hp;
    public float damage;
}
</code></pre>

<p>🧠 Hiểu đơn giản:</p>
<p>Đây là “file data” để designer chỉnh trong Inspector</p>

<hr/>

<h2>👾 BƯỚC 2 — Tạo object thật trong game</h2>
<p>👉 Ví dụ: Zombie, Robot</p>

<pre><code>public abstract class Enemy : MonoBehaviour
{
    protected float hp;
    protected float damage;

    public virtual void Init(EnemyConfig config)
    {
        hp = config.hp;
        damage = config.damage;
    }

    public abstract void Attack();
}
</code></pre>

<hr/>

<h2>🧟 BƯỚC 3 — Tạo các loại cụ thể</h2>

<pre><code>public class Zombie : Enemy
{
    public override void Attack()
    {
        Debug.Log("Zombie attack");
    }
}
</code></pre>

<hr/>

<h2>🔌 BƯỚC 4 — Tạo Interface</h2>

<pre><code>public interface IEnemy
{
    void Init(EnemyConfig config);
    void Attack();
}
</code></pre>

<p>👉 Sau đó cho Enemy implement:</p>

<pre><code>public abstract class Enemy : MonoBehaviour, IEnemy
</code></pre>

<p>🧠 Ý nghĩa:</p>
<p>Giúp code phía ngoài không cần biết Zombie hay Robot</p>

<hr/>

<h2>🏭 BƯỚC 5 — Tạo Factory</h2>

<pre><code>public interface IEnemyFactory
{
    IEnemy Create(EnemyConfig config, Vector3 pos);
}
</code></pre>

<pre><code>public class EnemyFactory : MonoBehaviour, IEnemyFactory
{
    public IEnemy Create(EnemyConfig config, Vector3 pos)
    {
        GameObject obj = Instantiate(config.prefab, pos, Quaternion.identity);

        IEnemy enemy = obj.GetComponent&lt;IEnemy&gt;();
        enemy.Init(config);

        return enemy;
    }
}
</code></pre>

<hr/>

<h2>🎮 BƯỚC 6 — Sử dụng</h2>

<pre><code>public class GameManager : MonoBehaviour
{
    [SerializeField] private EnemyFactory factory;
    [SerializeField] private EnemyConfig zombieConfig;

    void Start()
    {
        var enemy = factory.Create(zombieConfig, Vector3.zero);
        enemy.Attack();
    }
}
</code></pre>
