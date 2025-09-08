<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Thực hành Đạo hàm và Khảo sát hàm bậc ba</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/mathjs/11.8.0/math.js"></script>
  <script src="https://cdn.plot.ly/plotly-latest.min.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Roboto', sans-serif;
      margin: 0;
      padding: 20px;
      background-color: #f4f7f6;
      color: #333;
      line-height: 1.6;
    }
    .container {
      max-width: 900px;
      margin: 20px auto;
      background-color: #ffffff;
      padding: 30px;
      border-radius: 10px;
      box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
    }
    h1, h2, h3 {
      color: #2c3e50;
      text-align: center;
      margin-bottom: 25px;
    }
    h1 {
      font-size: 2.5em;
      border-bottom: 2px solid #3498db;
      padding-bottom: 10px;
      display: inline-block;
      margin-left: auto;
      margin-right: auto;
      width: auto;
    }
    .input-section {
      text-align: center;
      margin-bottom: 30px;
      padding: 20px;
      background-color: #ecf0f1;
      border-radius: 8px;
    }
    .input-section label {
      font-size: 1.1em;
      margin-bottom: 10px;
      display: block;
      color: #2c3e50;
    }
    .input-section input[type="text"] {
      width: calc(100% - 150px);
      max-width: 400px;
      padding: 12px 15px;
      border: 1px solid #ccc;
      border-radius: 5px;
      font-size: 1em;
      margin-right: 10px;
      box-sizing: border-box;
    }
    .input-section button {
      padding: 12px 25px;
      background-color: #3498db;
      color: white;
      border: none;
      border-radius: 5px;
      font-size: 1em;
      cursor: pointer;
      transition: background-color 0.3s ease;
    }
    .input-section button:hover {
      background-color: #2980b9;
    }
    .result-section {
      margin-top: 30px;
      background-color: #f9f9f9;
      padding: 25px;
      border-radius: 8px;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
    }
    .result-section h3 {
      text-align: left;
      color: #34495e;
      border-bottom: 1px dashed #bdc3c7;
      padding-bottom: 10px;
      margin-bottom: 20px;
    }
    .result-section p {
      margin-bottom: 10px;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 20px;
    }
    th, td {
      border: 1px solid #ddd;
      padding: 10px;
      text-align: center;
    }
    th {
      background-color: #3498db;
      color: white;
      font-weight: bold;
    }
    tr:nth-child(even) {
      background-color: #f2f2f2;
    }
    .graph-section {
      margin-top: 30px;
      padding: 25px;
      background-color: #f9f9f9;
      border-radius: 8px;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
    }
    #doThi {
      width: 100%;
      height: 500px;
      background-color: white;
      border-radius: 8px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.05);
    }
    .theory-section {
        margin-top: 40px;
        padding: 25px;
        background-color: #ecf0f1;
        border-radius: 8px;
        box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
    }
    .theory-section h3 {
        color: #2c3e50;
        text-align: left;
        border-bottom: 1px dashed #bdc3c7;
        padding-bottom: 10px;
        margin-bottom: 20px;
    }
    .theory-section ul {
        list-style-type: disc;
        margin-left: 20px;
    }
    .theory-section li {
        margin-bottom: 10px;
    }
    .example-section {
        margin-top: 40px;
        padding: 25px;
        background-color: #dbe4eb;
        border-radius: 8px;
        box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
    }
    .example-section h3 {
        color: #2c3e50;
        text-align: left;
        border-bottom: 1px dashed #bdc3c7;
        padding-bottom: 10px;
        margin-bottom: 20px;
    }
    .example-section pre {
        background-color: #e0e6eb;
        padding: 15px;
        border-radius: 5px;
        overflow-x: auto;
        font-family: 'Courier New', Courier, monospace;
        font-size: 0.9em;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1><span style="color:#e74c3c;">👩‍🎓</span> Thực hành Đạo hàm và Khảo sát hàm bậc ba <span style="color:#3498db;">👨‍🎓</span></h1>
    <p style="text-align: center; font-style: italic; color: #555;">Công cụ hỗ trợ học sinh lớp 12 thực hành môn Toán</p>

    <div class="input-section">
      <label for="hamso">Nhập hàm số bậc ba (ví dụ: `x^3 - 3*x^2 + 2` hoặc `2*x^3 + x - 1`):</label>
      <input type="text" id="hamso" value="x^3 - 3*x^2 + 2">
      <button onclick="khaosat()">Khảo sát ngay!</button>
    </div>

    <div class="result-section">
      <h3>💡 Kết quả Khảo sát:</h3>
      <div id="ketqua">
        <p><i>Hãy nhập một hàm số và nhấn "Khảo sát ngay!" để xem kết quả.</i></p>
      </div>
    </div>

    <div class="result-section">
      <h3>📈 Bảng biến thiên (Dựa trên cực trị):</h3>
      <div id="bang">
        <p><i>Bảng biến thiên sẽ hiển thị tại đây.</i></p>
      </div>
    </div>

    <div class="graph-section">
      <h3>📊 Đồ thị hàm số và đạo hàm:</h3>
      <div id="doThi"></div>
    </div>

    <div class="theory-section">
        <h3>📚 Tóm tắt lý thuyết: Khảo sát hàm số bậc ba</h3>
        <ul>
            <li>**Dạng chung:** \(y = ax^3 + bx^2 + cx + d \quad (a \neq 0)\)</li>
            <li>**Bước 1: Tập xác định:** \(D = \mathbb{R}\).</li>
            <li>**Bước 2: Đạo hàm:** Tính \(y'\) và tìm nghiệm của \(y' = 0\).
                <ul>
                    <li>Nếu \(y'=0\) có 2 nghiệm phân biệt: Hàm số có 2 cực trị (1 cực đại, 1 cực tiểu).</li>
                    <li>Nếu \(y'=0\) có nghiệm kép hoặc vô nghiệm: Hàm số không có cực trị.</li>
                </ul>
            </li>
            <li>**Bước 3: Lập bảng biến thiên:** Sắp xếp các nghiệm của \(y'=0\) (nếu có) trên trục số, xét dấu \(y'\) để xác định các khoảng đồng biến, nghịch biến và các điểm cực trị.</li>
            <li>**Bước 4: Tính giới hạn:** \(\lim_{x \to \pm\infty} y\).</li>
            <li>**Bước 5: Vẽ đồ thị:** Xác định các điểm đặc biệt (cực trị, giao với các trục tọa độ, điểm uốn) và vẽ đồ thị.</li>
        </ul>
    </div>

    <div class="example-section">
        <h3>📝 Ví dụ minh họa:</h3>
        <h4>Ví dụ 1: Khảo sát hàm số \(y = x^3 - 3x^2 + 2\)</h4>
        <p>Bạn có thể nhập trực tiếp hàm này vào ô và nhấn "Khảo sát ngay!" để xem kết quả.</p>
        <ul>
            <li>**Đạo hàm:** \(y' = 3x^2 - 6x\).</li>
            <li>**Nghiệm \(y'=0\):** \(3x^2 - 6x = 0 \Rightarrow 3x(x - 2) = 0 \Rightarrow x=0\) hoặc \(x=2\).</li>
            <li>**Cực trị:**
                <ul>
                    <li>Tại \(x=0\), \(y = 2\) (Cực đại).</li>
                    <li>Tại \(x=2\), \(y = -2\) (Cực tiểu).</li>
                </ul>
            </li>
        </ul>
        <h4>Ví dụ 2: Khảo sát hàm số \(y = x^3 + x - 1\)</h4>
        <p>Thử nhập hàm này vào ô để xem hàm số không có cực trị.</p>
        <ul>
            <li>**Đạo hàm:** \(y' = 3x^2 + 1\).</li>
            <li>**Nghiệm \(y'=0\):** \(3x^2 + 1 = 0\), vô nghiệm.</li>
            <li>**Kết luận:** Hàm số luôn đồng biến trên \(\mathbb{R}\) và không có cực trị.</li>
        </ul>
    </div>

    <p style="text-align: center; margin-top: 40px; font-size: 0.9em; color: #777;">&copy; 2023 Công cụ học tập Toán học. Thiết kế bởi AI.</p>
  </div>

  <script>
    // Hàm để giải phương trình bậc hai (cho y')
    math.solveEquation = function(equationStr, variable) {
        // Parse the expression from y' = 0
        let node = math.parse(equationStr);
        // Assuming it's in the form Ax^2 + Bx + C = 0
        // Extract coefficients
        let simplifiedNode = math.simplify(node).toString();
        let parts = simplifiedNode.split(' = ');
        if (parts.length < 2) return [];

        let expr = math.parse(parts[0]);
        let coeffs = expr.coefficients([variable]);

        if (coeffs.length === 3) { // Quadratic equation ax^2 + bx + c = 0
            let a = coeffs[2] ? coeffs[2].valueOf() : 0;
            let b = coeffs[1] ? coeffs[1].valueOf() : 0;
            let c = coeffs[0] ? coeffs[0].valueOf() : 0;

            if (a === 0) { // It's a linear equation bx + c = 0
                if (b === 0) {
                    return []; // No solution or infinite solutions
                }
                return [-c / b];
            }

            let delta = b*b - 4*a*c;
            if (delta < 0) {
                return []; // No real solutions
            } else if (delta === 0) {
                return [-b / (2*a)]; // One real solution
            } else {
                return [
                    (-b + Math.sqrt(delta)) / (2*a),
                    (-b - Math.sqrt(delta)) / (2*a)
                ]; // Two real solutions
            }
        } else if (coeffs.length === 2) { // Linear equation ax + b = 0
            let a = coeffs[1] ? coeffs[1].valueOf() : 0;
            let b = coeffs[0] ? coeffs[0].valueOf() : 0;
            if (a === 0) {
                return [];
            }
            return [-b / a];
        }
        return [];
    };

    function khaosat() {
      let exprStr = document.getElementById("hamso").value.trim();
      if (!exprStr) {
        alert("Vui lòng nhập hàm số để khảo sát!");
        return;
      }

      let expr;
      try {
        expr = math.parse(exprStr);
        // Simple check to ensure it's likely a cubic function for relevant results
        // This is a heuristic, not a strict mathematical check.
        const containsCubicTerm = expr.toString().includes('x^3') || expr.toString().includes('x * x * x');
        if (!containsCubicTerm && expr.coefficients(['x']).length > 3) {
             alert("Hàm số có vẻ không phải là hàm bậc ba hoặc có bậc cao hơn. \n" +
                   "Công cụ này được thiết kế tối ưu cho hàm bậc ba.\n" +
                   "Tuy nhiên, chúng tôi vẫn sẽ cố gắng tính toán đạo hàm và vẽ đồ thị.");
        }

      } catch (e) {
        document.getElementById("ketqua").innerHTML = `<p style="color:red;">Lỗi cú pháp hàm số: ${e.message}</p>`;
        document.getElementById("bang").innerHTML = `<p><i>Không thể tạo bảng biến thiên do lỗi hàm số.</i></p>`;
        Plotly.purge("doThi");
        return;
      }
      
      let dExpr = math.derivative(expr, 'x');
      let d2Expr = math.derivative(dExpr, 'x');

      // Tính nghiệm y' = 0
      let nghiem = [];
      try {
        // Use the custom solveEquation for y' = 0
        nghiem = math.solveEquation(dExpr.toString() + " = 0", "x");
      } catch (e) {
        // If custom solver fails or not applicable for complex cases
        console.warn("Custom solver failed, falling back to basic checks if possible.", e);
        nghiem = []; // Clear for safety
      }
      
      // Filter out non-real or NaN results from the custom solver
      nghiem = nghiem.filter(n => typeof n === 'number' && !isNaN(n));

      // Hiển thị đạo hàm
      let html = `<p><b>Hàm số:</b> \(y = ${math.parse(exprStr).toTex()}\)</p>`;
      html += `<p><b>Đạo hàm cấp 1:</b> \(y' = ${dExpr.toTex()}\)</p>`;
      html += `<p><b>Đạo hàm cấp 2:</b> \(y'' = ${d2Expr.toTex()}\)</p>`;
      
      if (nghiem.length > 0) {
          html += `<p><b>Nghiệm \(y' = 0\):</b> \(x \approx\) ${nghiem.map(n => n.toFixed(3)).join(', ')}</p>`;
      } else {
          html += `<p><b>Nghiệm \(y' = 0\):</b> Không có nghiệm thực hoặc nghiệm kép.</p>`;
      }


      // Bảng biến thiên
      let bangHTML = "<table><tr><th>x</th><th>y'</th><th>y</th></tr>";
      let diemCucTri = [];

      if (nghiem.length > 0) {
        nghiem.sort((a,b)=>a-b); // sắp xếp
        nghiem.forEach(xVal => {
          let yVal = expr.evaluate({x:xVal});
          let dd = d2Expr.evaluate({x:xVal});
          let loai = "";
          if (dd > 0.001) loai = "Cực tiểu"; // Use a small epsilon for comparison
          else if (dd < -0.001) loai = "Cực đại";
          else loai = "Điểm uốn?"; // Could be an inflection point if y'' = 0 here

          diemCucTri.push({x:xVal, y:yVal, loai:loai});
        });
      }

      if (diemCucTri.length > 0) {
        // Add negative infinity
        bangHTML += `<tr><td>\(-\infty\)</td><td></td><td></td></tr>`;
        
        diemCucTri.forEach(d => {
          bangHTML += `<tr><td>${d.x.toFixed(2)}</td><td>0</td><td>${d.y.toFixed(2)} (${d.loai})</td></tr>`;
        });
        // Add positive infinity
        bangHTML += `<tr><td>\(+\infty\)</td><td></td><td></td></tr>`;
      } else {
        // Check sign of y' to determine always increasing/decreasing
        let testPoint = 0;
        try {
            if (nghiem.length > 0) testPoint = nghiem[0] + 1; // Test point after root
            else if (dExpr.coefficients(['x']).length > 0) { // If it's a constant or linear, just use 0 or 1
                testPoint = 0; // Test at 0
            } else {
                testPoint = 1; // Default
            }

            let yPrimeSign = math.sign(dExpr.evaluate({x: testPoint}));
            if (yPrimeSign > 0) {
                bangHTML += `<tr><td>\(-\infty\)</td><td>+</td><td>Tăng dần</td></tr>`;
                bangHTML += `<tr><td>\(+\infty\)</td><td>+</td><td></td></tr>`;
                html += `<p><b>Tính đơn điệu:</b> Hàm số luôn đồng biến trên \(\mathbb{R}\).</p>`;
            } else if (yPrimeSign < 0) {
                bangHTML += `<tr><td>\(-\infty\)</td><td>-</td><td>Giảm dần</td></tr>`;
                bangHTML += `<tr><td>\(+\infty\)</td><td>-</td><td></td></tr>`;
                html += `<p><b>Tính đơn điệu:</b> Hàm số luôn nghịch biến trên \(\mathbb{R}\).</p>`;
            } else {
                bangHTML += `<tr><td colspan="3">Chưa xác định rõ tính đơn điệu (có thể là hằng số hoặc phức tạp hơn).</td></tr>`;
            }
        } catch (e) {
            bangHTML += `<tr><td colspan="3">Không thể xác định rõ tính đơn điệu.</td></tr>`;
        }
        html += `<p><b>Cực trị:</b> Hàm số không có cực trị.</p>`;
      }
      bangHTML += "</table>";

      document.getElementById("ketqua").innerHTML = html;
      document.getElementById("bang").innerHTML = bangHTML;

      // Render MathJax after updating content
      if (window.MathJax) {
          MathJax.typesetPromise();
      }

      // Vẽ đồ thị
      let minX = -5, maxX = 5;
      if (diemCucTri.length > 0) {
          minX = Math.min(...diemCucTri.map(d => d.x)) - 2;
          maxX = Math.max(...diemCucTri.map(d => d.x)) + 2;
      }
      minX = Math.max(minX, -10); // Ensure range is not too small
      maxX = Math.min(maxX, 10);  // Ensure range is not too large

      let X = math.range(minX, maxX, (maxX - minX) / 200).toArray(); // 200 points
      let Y = X.map(v => expr.evaluate({x:v}));
      let Yp = X.map(v => dExpr.evaluate({x:v}));

      let trace1 = {x: X, y: Y, mode:"lines", name:"y = f(x)", line:{color:"#3498db", width:3}};
      let trace2 = {x: X, y: Yp, mode:"lines", name:"y' = f'(x)", line:{color:"#e74c3c", dash:"dot", width:2}};
      
      let extremaPoints = diemCucTri.map(d => ({
        x:[d.x], y:[d.y], mode:"markers+text",
        text:[`${d.loai} (${d.x.toFixed(2)}; ${d.y.toFixed(2)})`], textposition:"top center",
        marker:{color:"#27ae60", size:10, symbol: d.loai === "Cực đại" ? "triangle-up" : (d.loai === "Cực tiểu" ? "triangle-down" : "circle")}
      }));

      let data = [trace1, trace2].concat(extremaPoints);
      let layout = {
        title:"Đồ thị hàm số và Đạo hàm cấp 1",
        xaxis:{
            title: "Trục x",
            zeroline:true,
            zerolinecolor: '#bbbbbb',
            zerolinewidth: 1,
            gridcolor: '#e0e0e0'
        },
        yaxis:{
            title: "Trục y",
            zeroline:true,
            zerolinecolor: '#bbbbbb',
            zerolinewidth: 1,
            gridcolor: '#e0e0e0'
        },
        hovermode: 'closest',
        plot_bgcolor: '#fcfcfc',
        paper_bgcolor: '#f9f9f9'
      };
      Plotly.newPlot("doThi", data, layout);
    }

    // Add MathJax for LaTeX rendering
    window.MathJax = {
      tex: {
        inlineMath: [['\\(', '\\)']],
        displayMath: [['\\[', '\\]']],
        processEscapes: true,
        processEnvironments: true
      },
      options: {
        ignoreHtmlClass: '.*', // Ignore anything with this class
        processHtmlClass: 'tex2jax_process' // Only process elements with this class
      }
    };
    (function () {
      var script = document.createElement('script');
      script.src = 'https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js';
      script.async = true;
      document.head.appendChild(script);
    })();

    // Run khảo sát on page load with default value
    document.addEventListener('DOMContentLoaded', khaosat);
  </script>
</body>
</html>
