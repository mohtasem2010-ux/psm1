import 'dart:math';
import 'package:flutter/material.dart';

void main() => runApp(
  const MaterialApp(debugShowCheckedModeBanner: false, home: WoodCutterApp()),
);

class PieceGroup {
  final double w, h;
  int qty;
  PieceGroup(this.w, this.h, this.qty);
}

class WoodPiece {
  final double origW, origH;
  double w, h, x = 0, y = 0;
  bool rotated = false;
  WoodPiece(this.origW, this.origH) : w = origW, h = origH;
  WoodPiece clone() => WoodPiece(origW, origH);
  void rotate() {
    double t = w;
    w = h;
    h = t;
    rotated = !rotated;
  }
}

class FreeRect {
  double x, y, w, h;
  FreeRect(this.x, this.y, this.w, this.h);
}

class SawCut {
  final double x1, y1, x2, y2;
  SawCut(this.x1, this.y1, this.x2, this.y2);
}

class WoodBoard {
  final double w, h;
  List<WoodPiece> pieces = [];
  List<FreeRect> freeRects = [];
  List<SawCut> cuts = [];
  WoodBoard(this.w, this.h) {
    freeRects.add(FreeRect(0, 0, w, h));
  }
  double get usedArea => pieces.fold(0, (s, p) => s + (p.w * p.h));
  double get wastePct =>
      (((w * h) - usedArea) / (w * h) * 100).clamp(0.0, 100.0);
}

class WoodCutterApp extends StatefulWidget {
  const WoodCutterApp({super.key});
  @override
  State<WoodCutterApp> createState() => WoodCutterAppState();
}

class WoodCutterAppState extends State<WoodCutterApp> {
  double bW = 244, bH = 122, origX = 0, origY = 0;
  final double kerf = 0.4;
  final wCtrl = TextEditingController(),
      hCtrl = TextEditingController(),
      qCtrl = TextEditingController(text: '1');
  List<PieceGroup> groups = [];
  List<WoodBoard> boards = [];
  int oversized = 0, totalValid = 0;
  WoodPiece? draggedPiece;
  bool isDropValid = true;
  Offset lastTapPos = Offset.zero;

  void addPiece() {
    double? w = double.tryParse(wCtrl.text), h = double.tryParse(hCtrl.text);
    int q = int.tryParse(qCtrl.text) ?? 1;
    if (w != null && h != null && w > 0 && h > 0 && q > 0) {
      setState(() {
        int idx = groups.indexWhere((g) => g.w == w && g.h == h);
        idx != -1 ? groups[idx].qty += q : groups.add(PieceGroup(w, h, q));
        wCtrl.clear();
        hCtrl.clear();
        qCtrl.text = '1';
        calculateBestLayout();
      });
    }
  }

  void decrementPiece(int i) => setState(() {
    groups[i].qty > 1 ? groups[i].qty-- : groups.removeAt(i);
    calculateBestLayout();
  });

  void showBoardSettings() {
    final bwC = TextEditingController(text: bW.toInt().toString()),
        bhC = TextEditingController(text: bH.toInt().toString());
    showDialog(
      context: context,
      builder: (ctx) => AlertDialog(
        title: const Text('أبعاد اللوح الأساسي (سم)'),
        content: Row(
          children: [
            Expanded(
              child: TextField(
                controller: bwC,
                keyboardType: TextInputType.number,
                decoration: const InputDecoration(labelText: 'العرض'),
              ),
            ),
            const SizedBox(width: 10),
            Expanded(
              child: TextField(
                controller: bhC,
                keyboardType: TextInputType.number,
                decoration: const InputDecoration(labelText: 'الارتفاع'),
              ),
            ),
          ],
        ),
        actions: [
          TextButton(
            onPressed: () => Navigator.pop(ctx),
            child: const Text('إلغاء'),
          ),
          ElevatedButton(
            onPressed: () {
              double? nw = double.tryParse(bwC.text),
                  nh = double.tryParse(bhC.text);
              if (nw != null && nh != null && nw > 0 && nh > 0) {
                setState(() {
                  bW = nw;
                  bH = nh;
                  calculateBestLayout();
                });
                Navigator.pop(ctx);
              }
            },
            child: const Text('حفظ'),
          ),
        ],
      ),
    );
  }

  void calculateBestLayout() {
    boards.clear();
    oversized = 0;
    totalValid = 0;
    if (groups.isEmpty) return;
    List<WoodPiece> valid = [];
    for (var g in groups) {
      bool fits = (g.w <= bW && g.h <= bH) || (g.h <= bW && g.w <= bH);
      for (int i = 0; i < g.qty; i++) {
        if (fits) {
          valid.add(WoodPiece(g.w, g.h));
          totalValid++;
        } else {
          oversized++;
        }
      }
    }
    if (valid.isEmpty) return;
    var candidates =
        [
          packBoard(valid, false, true),
          packBoard(valid, false, false),
          packBoard(valid, true, true),
          packBoard(valid, true, false),
        ]..sort(
          (a, b) => a.length != b.length
              ? a.length.compareTo(b.length)
              : b.first.usedArea.compareTo(a.first.usedArea),
        );
    boards = candidates.first;
  }

  List<WoodBoard> packBoard(List<WoodPiece> src, bool bySide, bool horiz) {
    var rem = src.map((p) => p.clone()).toList()
      ..sort(
        (a, b) => bySide
            ? max(b.origW, b.origH).compareTo(max(a.origW, a.origH))
            : (b.origW * b.origH).compareTo(a.origW * a.origH),
      );
    List<WoodBoard> res = [];
    for (var p in rem) {
      if (!res.any((b) => placePiece(b, p, horiz))) {
        var nb = WoodBoard(bW, bH);
        placePiece(nb, p, horiz);
        res.add(nb);
      }
    }
    return res;
  }

  bool placePiece(WoodBoard b, WoodPiece p, bool horiz) {
    int idx = -1;
    bool rot = false;
    double best = double.infinity;
    for (int i = 0; i < b.freeRects.length; i++) {
      var r = b.freeRects[i];
      if (p.origW <= r.w &&
          p.origH <= r.h &&
          min(r.w - p.origW, r.h - p.origH) < best) {
        best = min(r.w - p.origW, r.h - p.origH);
        idx = i;
        rot = false;
      }
      if (p.origH <= r.w &&
          p.origW <= r.h &&
          min(r.w - p.origH, r.h - p.origW) < best) {
        best = min(r.w - p.origH, r.h - p.origW);
        idx = i;
        rot = true;
      }
    }
    if (idx == -1) return false;
    var r = b.freeRects.removeAt(idx);
    if (rot) p.rotate();
    p.x = r.x;
    p.y = r.y;
    b.pieces.add(p);
    double rw = r.w - p.w - kerf, rh = r.h - p.h - kerf;
    if (horiz) {
      if (rh > 0) {
        b.cuts.add(
          SawCut(r.x, r.y + p.h + kerf / 2, r.x + r.w, r.y + p.h + kerf / 2),
        );
        b.freeRects.add(FreeRect(r.x, r.y + p.h + kerf, r.w, rh));
      }
      if (rw > 0) {
        b.cuts.add(
          SawCut(r.x + p.w + kerf / 2, r.y, r.x + p.w + kerf / 2, r.y + p.h),
        );
        b.freeRects.add(FreeRect(r.x + p.w + kerf, r.y, rw, p.h));
      }
    } else {
      if (rw > 0) {
        b.cuts.add(
          SawCut(r.x + p.w + kerf / 2, r.y, r.x + p.w + kerf / 2, r.y + r.h),
        );
        b.freeRects.add(FreeRect(r.x + p.w + kerf, r.y, rw, r.h));
      }
      if (rh > 0) {
        b.cuts.add(
          SawCut(r.x, r.y + p.h + kerf / 2, r.x + p.w, r.y + p.h + kerf / 2),
        );
        b.freeRects.add(FreeRect(r.x, r.y + p.h + kerf, p.w, rh));
      }
    }
    return true;
  }

  bool canFit(WoodBoard b, WoodPiece t, double nx, double ny) {
    if (nx < 0 || ny < 0 || nx + t.w > b.w || ny + t.h > b.h) return false;
    return !b.pieces.any(
      (o) =>
          o != t &&
          nx < o.x + o.w + kerf &&
          nx + t.w + kerf > o.x &&
          ny < o.y + o.h + kerf &&
          ny + t.h + kerf > o.y,
    );
  }

  void showMoveDialog(int fromIdx, WoodPiece p) {
    showDialog(
      context: context,
      builder: (ctx) => SimpleDialog(
        title: Text('نقل (${p.w.toInt()}×${p.h.toInt()}) إلى:'),
        children: [
          for (int i = 0; i < boards.length; i++)
            if (i != fromIdx)
              SimpleDialogOption(
                onPressed: () {
                  Navigator.pop(ctx);
                  movePiece(fromIdx, i, p);
                },
                child: Text(
                  'اللوح #${i + 1} (هدر: ${boards[i].wastePct.toStringAsFixed(1)}%)',
                ),
              ),
          SimpleDialogOption(
            onPressed: () {
              Navigator.pop(ctx);
              movePiece(fromIdx, -1, p);
            },
            child: const Text(
              '+ فتح لوح جديد',
              style: TextStyle(color: Colors.teal, fontWeight: FontWeight.bold),
            ),
          ),
        ],
      ),
    );
  }

  void movePiece(int from, int to, WoodPiece p) {
    if (to == -1) {
      setState(() {
        boards[from].pieces.remove(p);
        boards[from].cuts.clear();
        boards.add(
          WoodBoard(bW, bH)
            ..pieces.add(
              p
                ..x = 0
                ..y = 0,
            ),
        );
        if (boards[from].pieces.isEmpty) boards.removeAt(from);
      });
      return showMsg('تم النقل إلى لوح جديد');
    }
    var tb = boards[to];
    for (int a = 0; a < 2; a++) {
      if (a == 1) p.rotate();
      for (double y = 0; y <= tb.h - p.h + 0.01; y += 0.5) {
        for (double x = 0; x <= tb.w - p.w + 0.01; x += 0.5) {
          if (canFit(tb, p, x, y)) {
            setState(() {
              boards[from].pieces.remove(p);
              boards[from].cuts.clear();
              tb.pieces.add(
                p
                  ..x = x
                  ..y = y,
              );
              tb.cuts.clear();
              if (boards[from].pieces.isEmpty) boards.removeAt(from);
            });
            return showMsg('تم النقل إلى اللوح #${to + 1}');
          }
        }
      }
      if (a == 1) p.rotate();
    }
    showMsg('اللوح #${to + 1} ممتلئ!');
  }

  void showMsg(String m) => ScaffoldMessenger.of(context)
    ..clearSnackBars()
    ..showSnackBar(
      SnackBar(content: Text(m), duration: const Duration(seconds: 2)),
    );

  WoodPiece? hitTest(WoodBoard b, Offset pos, double sx, double sy) {
    double tx = pos.dx / sx, ty = pos.dy / sy;
    for (int j = b.pieces.length - 1; j >= 0; j--) {
      var p = b.pieces[j];
      if (tx >= p.x && tx <= p.x + p.w && ty >= p.y && ty <= p.y + p.h)
        return p;
    }
    return null;
  }

  @override
  Widget build(BuildContext context) {
    double avgW = boards.isEmpty
        ? 0
        : boards.fold(0.0, (s, b) => s + b.wastePct) / boards.length;
    return Scaffold(
      appBar: AppBar(
        title: Text(
          'قص الخشب (${bW.toInt()}×${bH.toInt()})',
          style: const TextStyle(fontSize: 17),
        ),
        backgroundColor: Colors.brown[700],
        foregroundColor: Colors.white,
        actions: [
          IconButton(
            icon: const Icon(Icons.settings),
            onPressed: showBoardSettings,
          ),
          IconButton(
            icon: const Icon(Icons.delete_sweep),
            onPressed: () => setState(() {
              groups.clear();
              boards.clear();
              oversized = 0;
              totalValid = 0;
            }),
          ),
        ],
      ),
      body: Padding(
        padding: const EdgeInsets.all(12),
        child: Column(
          children: [
            Row(
              children: [
                Expanded(
                  child: TextField(
                    controller: wCtrl,
                    keyboardType: TextInputType.number,
                    decoration: const InputDecoration(
                      labelText: 'العرض',
                      border: OutlineInputBorder(),
                    ),
                  ),
                ),
                const SizedBox(width: 6),
                Expanded(
                  child: TextField(
                    controller: hCtrl,
                    keyboardType: TextInputType.number,
                    decoration: const InputDecoration(
                      labelText: 'الارتفاع',
                      border: OutlineInputBorder(),
                    ),
                  ),
                ),
                const SizedBox(width: 6),
                Expanded(
                  child: TextField(
                    controller: qCtrl,
                    keyboardType: TextInputType.number,
                    decoration: const InputDecoration(
                      labelText: 'العدد',
                      border: OutlineInputBorder(),
                    ),
                  ),
                ),
                const SizedBox(width: 6),
                ElevatedButton(
                  onPressed: addPiece,
                  style: ElevatedButton.styleFrom(
                    backgroundColor: Colors.brown,
                    foregroundColor: Colors.white,
                    padding: const EdgeInsets.symmetric(vertical: 18),
                  ),
                  child: const Text('إضافة'),
                ),
              ],
            ),
            if (groups.isNotEmpty)
              SizedBox(
                height: 44,
                child: ListView.separated(
                  scrollDirection: Axis.horizontal,
                  itemCount: groups.length,
                  separatorBuilder: (ctx, idx) => const SizedBox(width: 6),
                  itemBuilder: (ctx, i) => Chip(
                    backgroundColor: Colors.brown[50],
                    label: Text(
                      '${groups[i].w.toInt()}×${groups[i].h.toInt()} (${groups[i].qty})',
                      style: const TextStyle(
                        fontSize: 12,
                        fontWeight: FontWeight.bold,
                      ),
                    ),
                    deleteIcon: const Icon(
                      Icons.remove_circle_outline,
                      size: 18,
                      color: Colors.red,
                    ),
                    onDeleted: () => decrementPiece(i),
                  ),
                ),
              ),
            if (boards.isNotEmpty)
              Padding(
                padding: const EdgeInsets.symmetric(vertical: 6),
                child: Text(
                  'الألواح: ${boards.length} | القطع: $totalValid | الهدر: ${avgW.toStringAsFixed(1)}%',
                  style: const TextStyle(fontWeight: FontWeight.bold),
                ),
              ),
            if (oversized > 0)
              Text(
                'تنبيه: $oversized قطعة أكبر من اللوح!',
                style: const TextStyle(color: Colors.red),
              ),
            Expanded(
              child: ListView.builder(
                itemCount: boards.length,
                itemBuilder: (ctx, i) {
                  var b = boards[i];
                  return Card(
                    margin: const EdgeInsets.only(bottom: 10),
                    child: Padding(
                      padding: const EdgeInsets.all(8),
                      child: Column(
                        children: [
                          Row(
                            mainAxisAlignment: MainAxisAlignment.spaceBetween,
                            children: [
                              Text(
                                'لوح #${i + 1} (${b.w.toInt()}×${b.h.toInt()})',
                                style: const TextStyle(
                                  fontWeight: FontWeight.bold,
                                ),
                              ),
                              Text(
                                'الهدر: ${b.wastePct.toStringAsFixed(1)}%',
                                style: TextStyle(
                                  color: b.wastePct > 30
                                      ? Colors.red
                                      : Colors.teal,
                                  fontWeight: FontWeight.bold,
                                ),
                              ),
                            ],
                          ),
                          const SizedBox(height: 6),
                          AspectRatio(
                            aspectRatio: b.w / b.h,
                            child: LayoutBuilder(
                              builder: (ctx, c) {
                                double sx = c.maxWidth / b.w,
                                    sy = c.maxHeight / b.h;
                                return GestureDetector(
                                  onTapDown: (d) =>
                                      lastTapPos = d.localPosition,
                                  onTap: () {
                                    var p = hitTest(b, lastTapPos, sx, sy);
                                    if (p != null) showMoveDialog(i, p);
                                  },
                                  onDoubleTap: () {
                                    var p = hitTest(b, lastTapPos, sx, sy);
                                    if (p != null) {
                                      p.rotate();
                                      canFit(b, p, p.x, p.y)
                                          ? setState(() => b.cuts.clear())
                                          : {
                                              p.rotate(),
                                              showMsg('لا توجد مساحة للتدوير!'),
                                            };
                                    }
                                  },
                                  onPanStart: (d) {
                                    var p = hitTest(b, d.localPosition, sx, sy);
                                    if (p != null)
                                      setState(() {
                                        draggedPiece = p;
                                        origX = p.x;
                                        origY = p.y;
                                        isDropValid = true;
                                        b.pieces
                                          ..remove(p)
                                          ..add(p);
                                      });
                                  },
                                  onPanUpdate: (d) {
                                    if (draggedPiece == null) return;
                                    setState(() {
                                      draggedPiece!.x += d.delta.dx / sx;
                                      draggedPiece!.y += d.delta.dy / sy;
                                      if (draggedPiece!.x.abs() < 1.5)
                                        draggedPiece!.x = 0;
                                      if (draggedPiece!.y.abs() < 1.5)
                                        draggedPiece!.y = 0;
                                      isDropValid = canFit(
                                        b,
                                        draggedPiece!,
                                        draggedPiece!.x,
                                        draggedPiece!.y,
                                      );
                                    });
                                  },
                                  onPanEnd: (d) {
                                    if (draggedPiece == null) return;
                                    setState(() {
                                      if (!isDropValid) {
                                        draggedPiece!.x = origX;
                                        draggedPiece!.y = origY;
                                      } else {
                                        b.cuts.clear();
                                      }
                                      draggedPiece = null;
                                      isDropValid = true;
                                    });
                                  },
                                  child: Container(
                                    decoration: BoxDecoration(
                                      color: const Color(0xFFD7B899),
                                      border: Border.all(
                                        color: Colors.brown,
                                        width: 2,
                                      ),
                                    ),
                                    child: CustomPaint(
                                      painter: BoardPainter(
                                        b.w,
                                        b.h,
                                        b.pieces,
                                        b.cuts,
                                        draggedPiece,
                                        isDropValid,
                                      ),
                                    ),
                                  ),
                                );
                              },
                            ),
                          ),
                        ],
                      ),
                    ),
                  );
                },
              ),
            ),
            const Text(
              'نقرة: نقل للوح آخر | نقر مزدوج: تدوير | سحب: تحريك',
              style: TextStyle(fontSize: 11, color: Colors.grey),
            ),
          ],
        ),
      ),
    );
  }
}

class BoardPainter extends CustomPainter {
  final double bW, bH;
  final List pieces;
  final List cuts;
  final WoodPiece? dragged;
  final bool valid;
  BoardPainter(
    this.bW,
    this.bH,
    this.pieces,
    this.cuts,
    this.dragged,
    this.valid,
  );
  @override
  void paint(Canvas canvas, Size size) {
    double sx = size.width / bW, sy = size.height / bH;
    final pNorm = Paint()..color = Colors.teal[600]!,
        pRot = Paint()..color = Colors.indigo[500]!;
    final pVal = Paint()..color = Colors.green[600]!,
        pInv = Paint()..color = Colors.red[600]!.withValues(alpha: 0.85);
    final pBord = Paint()
      ..color = Colors.white
      ..style = PaintingStyle.stroke
      ..strokeWidth = 1.2;
    final pCut = Paint()
      ..color = Colors.amberAccent
      ..style = PaintingStyle.stroke
      ..strokeWidth = 1.8;
    for (var p in pieces) {
      Rect r = Rect.fromLTWH(p.x * sx, p.y * sy, p.w * sx, p.h * sy);
      canvas.drawRect(
        r,
        (p == dragged) ? (valid ? pVal : pInv) : (p.rotated ? pRot : pNorm),
      );
      canvas.drawRect(r, pBord);
      final tp = TextPainter(
        text: TextSpan(
          text: '${p.w.toInt()}×${p.h.toInt()}${p.rotated ? " ↻" : ""}',
          style: const TextStyle(
            color: Colors.white,
            fontSize: 10,
            fontWeight: FontWeight.bold,
          ),
        ),
        textDirection: TextDirection.ltr,
      )..layout();
      if (r.width > tp.width && r.height > tp.height)
        tp.paint(
          canvas,
          Offset(r.center.dx - tp.width / 2, r.center.dy - tp.height / 2),
        );
    }
    for (var c in cuts) {
      Offset p1 = Offset(c.x1 * sx, c.y1 * sy),
          p2 = Offset(c.x2 * sx, c.y2 * sy);
      double dist = (p2 - p1).distance;
      for (double d = 0; d < dist; d += 10) {
        canvas.drawLine(
          Offset.lerp(p1, p2, d / dist)!,
          Offset.lerp(p1, p2, min(d + 5, dist) / dist)!,
          pCut,
        );
      }
    }
  }

  @override
  bool shouldRepaint(covariant CustomPainter oldDelegate) => true;
}
