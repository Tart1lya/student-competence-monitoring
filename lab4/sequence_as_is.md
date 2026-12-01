<?xml version="1.0" encoding="utf-8"?>
<mxfile host="app.diagrams.net" modified="2026-12-01T18:30:00.000Z" agent="ChatGPT" version="24.7.17" type="device">
  <diagram id="sequence-as-is" name="Sequence AS-IS">
    <mxGraphModel dx="1400" dy="900" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="1800" pageHeight="1020" math="0" shadow="0">
      <root>
        <mxCell id="0"/>
        <mxCell id="1" parent="0"/>
        <mxCell id="title" vertex="1" parent="1" value="Диаграмма последовательности AS-IS — мониторинг формирования компетенций" style="text;html=1;strokeColor=none;fillColor=none;fontFamily=Arial;fontSize=20;fontStyle=1;align=center;">
          <mxGeometry x="70" y="8" width="1660" height="35" as="geometry"/>
        </mxCell>
        <mxCell id="teacher" vertex="1" parent="1" value="Преподаватель" style="shape=umlActor;html=1;verticalLabelPosition=bottom;verticalAlign=top;align=center;whiteSpace=wrap;fontFamily=Arial;fontSize=14;strokeColor=#222222;fillColor=#FFFFFF;fontColor=#111111;">
          <mxGeometry x="130" y="65" width="90" height="90" as="geometry"/>
        </mxCell>
        <mxCell id="teacher_life" vertex="1" parent="1" value="" style="dashed=1;dashPattern=6 5;strokeColor=#666666;fillColor=none;">
          <mxGeometry x="175" y="155" width="2" height="820" as="geometry"/>
        </mxCell>
        <mxCell id="moodle" vertex="1" parent="1" value="Moodle" style="rounded=0;whiteSpace=wrap;html=1;align=center;verticalAlign=middle;fontSize=16;fontStyle=1;fontColor=#111111;strokeColor=#222222;fillColor=#FFFFFF;fontFamily=Arial;">
          <mxGeometry x="440" y="65" width="160" height="65" as="geometry"/>
        </mxCell>
        <mxCell id="moodle_life" vertex="1" parent="1" value="" style="dashed=1;dashPattern=6 5;strokeColor=#666666;fillColor=none;">
          <mxGeometry x="520" y="155" width="2" height="820" as="geometry"/>
        </mxCell>
        <mxCell id="methodist" vertex="1" parent="1" value="Методист" style="shape=umlActor;html=1;verticalLabelPosition=bottom;verticalAlign=top;align=center;whiteSpace=wrap;fontFamily=Arial;fontSize=14;strokeColor=#222222;fillColor=#FFFFFF;fontColor=#111111;">
          <mxGeometry x="810" y="65" width="90" height="90" as="geometry"/>
        </mxCell>
        <mxCell id="methodist_life" vertex="1" parent="1" value="" style="dashed=1;dashPattern=6 5;strokeColor=#666666;fillColor=none;">
          <mxGeometry x="855" y="155" width="2" height="820" as="geometry"/>
        </mxCell>
        <mxCell id="excel" vertex="1" parent="1" value="Таблицы / Excel" style="rounded=0;whiteSpace=wrap;html=1;align=center;verticalAlign=middle;fontSize=16;fontStyle=1;fontColor=#111111;strokeColor=#222222;fillColor=#FFFFFF;fontFamily=Arial;">
          <mxGeometry x="1120" y="65" width="160" height="65" as="geometry"/>
        </mxCell>
        <mxCell id="excel_life" vertex="1" parent="1" value="" style="dashed=1;dashPattern=6 5;strokeColor=#666666;fillColor=none;">
          <mxGeometry x="1200" y="155" width="2" height="820" as="geometry"/>
        </mxCell>
        <mxCell id="rop" vertex="1" parent="1" value="Руководитель ОП" style="shape=umlActor;html=1;verticalLabelPosition=bottom;verticalAlign=top;align=center;whiteSpace=wrap;fontFamily=Arial;fontSize=14;strokeColor=#222222;fillColor=#FFFFFF;fontColor=#111111;">
          <mxGeometry x="1510" y="65" width="90" height="90" as="geometry"/>
        </mxCell>
        <mxCell id="rop_life" vertex="1" parent="1" value="" style="dashed=1;dashPattern=6 5;strokeColor=#666666;fillColor=none;">
          <mxGeometry x="1555" y="155" width="2" height="820" as="geometry"/>
        </mxCell>
        <mxCell id="lbl0" vertex="1" parent="1" value="1. Преподаватель фиксирует результаты оценивания" style="text;html=1;align=center;verticalAlign=middle;whiteSpace=wrap;strokeColor=none;fillColor=none;fontFamily=Arial;fontSize=14;fontColor=#111111;">
          <mxGeometry x="330" y="180" width="1050" height="28" as="geometry"/>
        </mxCell>
        <mxCell id="src0" vertex="1" parent="1" value="" style="opacity=0;strokeColor=none;fillColor=none;">
          <mxGeometry x="175" y="217" width="1" height="1" as="geometry"/>
        </mxCell>
        <mxCell id="dst0" vertex="1" parent="1" value="" style="opacity=0;strokeColor=none;fillColor=none;">
          <mxGeometry x="520" y="217" width="1" height="1" as="geometry"/>
        </mxCell>
        <mxCell id="msg0" edge="1" parent="1" source="src0" target="dst0" value="" style="edgeStyle=none;html=1;strokeColor=#222222;strokeWidth=1.3;endArrow=block;endFill=1;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="lbl1" vertex="1" parent="1" value="2. Методист запрашивает результаты обучения" style="text;html=1;align=center;verticalAlign=middle;whiteSpace=wrap;strokeColor=none;fillColor=none;fontFamily=Arial;fontSize=14;fontColor=#111111;">
          <mxGeometry x="330" y="262" width="1050" height="28" as="geometry"/>
        </mxCell>
        <mxCell id="src1" vertex="1" parent="1" value="" style="opacity=0;strokeColor=none;fillColor=none;">
          <mxGeometry x="855" y="299" width="1" height="1" as="geometry"/>
        </mxCell>
        <mxCell id="dst1" vertex="1" parent="1" value="" style="opacity=0;strokeColor=none;fillColor=none;">
          <mxGeometry x="520" y="299" width="1" height="1" as="geometry"/>
        </mxCell>
        <mxCell id="msg1" edge="1" parent="1" source="src1" target="dst1" value="" style="edgeStyle=none;html=1;strokeColor=#222222;strokeWidth=1.3;endArrow=block;endFill=1;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="lbl2" vertex="1" parent="1" value="3. Moodle предоставляет сведения об оценках" style="text;html=1;align=center;verticalAlign=middle;whiteSpace=wrap;strokeColor=none;fillColor=none;fontFamily=Arial;fontSize=14;fontColor=#111111;">
          <mxGeometry x="330" y="344" width="1050" height="28" as="geometry"/>
        </mxCell>
        <mxCell id="src2" vertex="1" parent="1" value="" style="opacity=0;strokeColor=none;fillColor=none;">
          <mxGeometry x="520" y="381" width="1" height="1" as="geometry"/>
        </mxCell>
        <mxCell id="dst2" vertex="1" parent="1" value="" style="opacity=0;strokeColor=none;fillColor=none;">
          <mxGeometry x="855" y="381" width="1" height="1" as="geometry"/>
        </mxCell>
        <mxCell id="msg2" edge="1" parent="1" source="src2" target="dst2" value="" style="edgeStyle=none;html=1;strokeColor=#222222;strokeWidth=1.3;endArrow=block;endFill=1;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="lbl3" vertex="1" parent="1" value="4. Методист выгружает данные и собирает дополнительные сведения" style="text;html=1;align=center;verticalAlign=middle;whiteSpace=wrap;strokeColor=none;fillColor=none;fontFamily=Arial;fontSize=14;fontColor=#111111;">
          <mxGeometry x="330" y="426" width="1050" height="28" as="geometry"/>
        </mxCell>
        <mxCell id="src3" vertex="1" parent="1" value="" style="opacity=0;strokeColor=none;fillColor=none;">
          <mxGeometry x="855" y="463" width="1" height="1" as="geometry"/>
        </mxCell>
        <mxCell id="dst3" vertex="1" parent="1" value="" style="opacity=0;strokeColor=none;fillColor=none;">
          <mxGeometry x="1200" y="463" width="1" height="1" as="geometry"/>
        </mxCell>
        <mxCell id="msg3" edge="1" parent="1" source="src3" target="dst3" value="" style="edgeStyle=none;html=1;strokeColor=#222222;strokeWidth=1.3;endArrow=block;endFill=1;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="lbl4" vertex="1" parent="1" value="5. Методист вручную сопоставляет результаты с компетенциями" style="text;html=1;align=center;verticalAlign=middle;whiteSpace=wrap;strokeColor=none;fillColor=none;fontFamily=Arial;fontSize=14;fontColor=#111111;">
          <mxGeometry x="330" y="508" width="1050" height="28" as="geometry"/>
        </mxCell>
        <mxCell id="src4" vertex="1" parent="1" value="" style="opacity=0;strokeColor=none;fillColor=none;">
          <mxGeometry x="855" y="545" width="1" height="1" as="geometry"/>
        </mxCell>
        <mxCell id="dst4" vertex="1" parent="1" value="" style="opacity=0;strokeColor=none;fillColor=none;">
          <mxGeometry x="1200" y="545" width="1" height="1" as="geometry"/>
        </mxCell>
        <mxCell id="msg4" edge="1" parent="1" source="src4" target="dst4" value="" style="edgeStyle=none;html=1;strokeColor=#222222;strokeWidth=1.3;endArrow=block;endFill=1;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="lbl5" vertex="1" parent="1" value="6. Методист рассчитывает показатели сформированности" style="text;html=1;align=center;verticalAlign=middle;whiteSpace=wrap;strokeColor=none;fillColor=none;fontFamily=Arial;fontSize=14;fontColor=#111111;">
          <mxGeometry x="330" y="590" width="1050" height="28" as="geometry"/>
        </mxCell>
        <mxCell id="src5" vertex="1" parent="1" value="" style="opacity=0;strokeColor=none;fillColor=none;">
          <mxGeometry x="855" y="627" width="1" height="1" as="geometry"/>
        </mxCell>
        <mxCell id="dst5" vertex="1" parent="1" value="" style="opacity=0;strokeColor=none;fillColor=none;">
          <mxGeometry x="1200" y="627" width="1" height="1" as="geometry"/>
        </mxCell>
        <mxCell id="msg5" edge="1" parent="1" source="src5" target="dst5" value="" style="edgeStyle=none;html=1;strokeColor=#222222;strokeWidth=1.3;endArrow=block;endFill=1;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="lbl6" vertex="1" parent="1" value="7. Методист оформляет сводную таблицу и отчёт" style="text;html=1;align=center;verticalAlign=middle;whiteSpace=wrap;strokeColor=none;fillColor=none;fontFamily=Arial;fontSize=14;fontColor=#111111;">
          <mxGeometry x="330" y="672" width="1050" height="28" as="geometry"/>
        </mxCell>
        <mxCell id="src6" vertex="1" parent="1" value="" style="opacity=0;strokeColor=none;fillColor=none;">
          <mxGeometry x="855" y="709" width="1" height="1" as="geometry"/>
        </mxCell>
        <mxCell id="dst6" vertex="1" parent="1" value="" style="opacity=0;strokeColor=none;fillColor=none;">
          <mxGeometry x="1200" y="709" width="1" height="1" as="geometry"/>
        </mxCell>
        <mxCell id="msg6" edge="1" parent="1" source="src6" target="dst6" value="" style="edgeStyle=none;html=1;strokeColor=#222222;strokeWidth=1.3;endArrow=block;endFill=1;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="lbl7" vertex="1" parent="1" value="8. Руководитель ОП получает отчёт и анализирует показатели" style="text;html=1;align=center;verticalAlign=middle;whiteSpace=wrap;strokeColor=none;fillColor=none;fontFamily=Arial;fontSize=14;fontColor=#111111;">
          <mxGeometry x="330" y="754" width="1050" height="28" as="geometry"/>
        </mxCell>
        <mxCell id="src7" vertex="1" parent="1" value="" style="opacity=0;strokeColor=none;fillColor=none;">
          <mxGeometry x="1200" y="791" width="1" height="1" as="geometry"/>
        </mxCell>
        <mxCell id="dst7" vertex="1" parent="1" value="" style="opacity=0;strokeColor=none;fillColor=none;">
          <mxGeometry x="1555" y="791" width="1" height="1" as="geometry"/>
        </mxCell>
        <mxCell id="msg7" edge="1" parent="1" source="src7" target="dst7" value="" style="edgeStyle=none;html=1;strokeColor=#222222;strokeWidth=1.3;endArrow=block;endFill=1;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="lbl8" vertex="1" parent="1" value="9. Руководитель ОП запрашивает уточнение при выявлении пробелов" style="text;html=1;align=center;verticalAlign=middle;whiteSpace=wrap;strokeColor=none;fillColor=none;fontFamily=Arial;fontSize=14;fontColor=#111111;">
          <mxGeometry x="330" y="836" width="1050" height="28" as="geometry"/>
        </mxCell>
        <mxCell id="src8" vertex="1" parent="1" value="" style="opacity=0;strokeColor=none;fillColor=none;">
          <mxGeometry x="1555" y="873" width="1" height="1" as="geometry"/>
        </mxCell>
        <mxCell id="dst8" vertex="1" parent="1" value="" style="opacity=0;strokeColor=none;fillColor=none;">
          <mxGeometry x="855" y="873" width="1" height="1" as="geometry"/>
        </mxCell>
        <mxCell id="msg8" edge="1" parent="1" source="src8" target="dst8" value="" style="edgeStyle=none;html=1;strokeColor=#222222;strokeWidth=1.3;endArrow=block;endFill=1;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
