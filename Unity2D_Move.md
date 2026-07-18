using UnityEngine;

public class PlayerController : MonoBehaviour
{
    [Header("移动参数")]
    public float moveSpeed = 5f;          // 水平移动速度
    public float jumpForce = 8f;          // 跳跃力度

    [Header("地面检测")]
    public LayerMask groundLayer;         // 地面层（用于检测地面）
    public Transform groundCheckPoint;    // 地面检测点（通常放在角色脚底）
    public float checkRadius = 0.2f;      // 检测半径

    [Header("动画参数（可选）")]
    public Animator animator;             // 动画控制器（可拖拽赋值）
    private string animSpeed = "Speed";   // 动画参数名：水平速度
    private string animGrounded = "Grounded"; // 动画参数名：是否在地面

    // 组件引用
    private Rigidbody2D rb;
    private bool isGrounded;

    void Start()
    {
        // 获取 Rigidbody2D 组件
        rb = GetComponent<Rigidbody2D>();
        // 如果没有手动赋值 Animator，尝试自动获取
        if (animator == null)
            animator = GetComponent<Animator>();
    }

    void Update()
    {
        // ---------- 跳跃检测（在 Update 中处理输入） ----------
        if (Input.GetButtonDown("Jump") && isGrounded)
        {
            // 施加向上的瞬间速度（跳跃）
            rb.velocity = new Vector2(rb.velocity.x, jumpForce);
            // 可选：跳跃时重置垂直速度，避免按跳跃时受重力影响导致力度不足
            // rb.velocity = new Vector2(rb.velocity.x, jumpForce);
        }

        // ---------- 地面检测（每帧更新） ----------
        // 用圆形检测玩家脚下是否有地面层
        isGrounded = Physics2D.OverlapCircle(groundCheckPoint.position, checkRadius, groundLayer);

        // ---------- 动画控制 ----------
        if (animator != null)
        {
            // 水平速度的绝对值作为 Speed 参数（控制跑步动画）
            float horizontalSpeed = Mathf.Abs(rb.velocity.x);
            animator.SetFloat(animSpeed, horizontalSpeed);
            // 设置地面标志（控制跳跃/落地动画）
            animator.SetBool(animGrounded, isGrounded);
        }
    }

    void FixedUpdate()
    {
        // ---------- 水平移动（物理更新） ----------
        // 获取水平输入（-1 ~ 1）
        float moveInput = Input.GetAxis("Horizontal");
        // 设置刚体水平速度，垂直速度保持不变（保留重力影响）
        rb.velocity = new Vector2(moveInput * moveSpeed, rb.velocity.y);

        // 可选：角色朝向（根据移动方向翻转 Sprite）
        if (moveInput != 0)
        {
            // 方法1：修改局部缩放（适用于 SpriteRenderer）
            Vector3 scale = transform.localScale;
            scale.x = Mathf.Abs(scale.x) * (moveInput > 0 ? 1 : -1);
            transform.localScale = scale;
            // 方法2：使用 Transform.right（如果Sprite朝向默认右）
            // transform.right = moveInput > 0 ? Vector3.right : Vector3.left;
        }
    }

    // 可视化地面检测点（方便调试）
    void OnDrawGizmosSelected()
    {
        if (groundCheckPoint != null)
        {
            Gizmos.color = Color.green;
            Gizmos.DrawWireSphere(groundCheckPoint.position, checkRadius);
        }
    }
}