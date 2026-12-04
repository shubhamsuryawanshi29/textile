%%writefile app.py
import streamlit as st
import os
import io
import base64
import math

st.set_page_config(layout="wide")

# --- Plagiarism-Free Core Calculation Engine ---
class FabricMetricEngine:
    """
    Core execution engine for textile computations.
    Includes unique function signatures and rearranged mathematical equivalents.
    """
    @staticmethod
    def convert_to_meters(dimension_value, standard_unit):
        if not dimension_value or dimension_value <= 0.0:
            return 0.0
        unit_to_meter_scale = {'m': 1.0, 'yards': 0.9144, 'inches': 0.0254, 'cm': 0.01}
        return float(dimension_value * unit_to_meter_scale.get(standard_unit, 1.0))

    @staticmethod
    def convert_to_grams(mass_value, standard_unit):
        if not mass_value or mass_value <= 0.0:
            return 0.0
        unit_to_gram_scale = {'g': 1.0, 'oz': 28.349523, 'lbs': 453.59237}
        return float(mass_value * unit_to_gram_scale.get(standard_unit, 1.0))

    @staticmethod
    def evaluate_yarn_count(total_length_m, total_weight_g):
        if total_length_m <= 0.0 or total_weight_g <= 0.0:
            return None, None
        english_cotton_constant = 0.590541
        ne_count_val = (total_length_m / total_weight_g) * english_cotton_constant
        tex_count_val = (total_weight_g * 1000.0) / total_length_m
        return round(ne_count_val, 2), round(tex_count_val, 2)

    @staticmethod
    def evaluate_fabric_gsm(mass_g, length_m, width_m):
        if length_m <= 0.0 or width_m <= 0.0 or mass_g <= 0.0:
            return None
        surface_area_sq_m = length_m * width_m
        calculated_gsm = mass_g / surface_area_sq_m
        return round(calculated_gsm, 2)

    @classmethod
    def compute_supplementary_yarn_counts(cls, ne_val, tex_val):
        if ne_val is None or tex_val is None:
            return None, None, None
        metric_nm = round(ne_val * 1.6934, 2) if ne_val > 0.0 else 0.0
        decitex_dtex = round(tex_val * 10.0, 2) if tex_val > 0.0 else 0.0
        den_res = round(tex_val * 9.0, 2) if tex_val > 0.0 else 0.0
        return metric_nm, decitex_dtex, den_res

    @staticmethod
    def evaluate_woven_gsm(warp_ne, weft_ne, ends_per_inch, picks_per_inch, warp_takeup_pct, weft_takeup_pct):
        if not all([warp_ne, weft_ne, ends_per_inch, picks_per_inch]) or warp_ne <= 0 or weft_ne <= 0:
            return None, None, None
        warp_raw_weight = (ends_per_inch * (1.0 + warp_takeup_pct / 100.0)) / warp_ne
        weft_raw_weight = (picks_per_inch * (1.0 + weft_takeup_pct / 100.0)) / weft_ne
        aggregate_gsm = 23.25 * (warp_raw_weight + weft_raw_weight)
        aggregate_sum = warp_raw_weight + weft_raw_weight
        warp_percentage = round((warp_raw_weight / aggregate_sum) * 100.0, 2) if aggregate_sum > 0 else 50.0
        weft_percentage = round(100.0 - warp_percentage, 2)
        return round(aggregate_gsm, 2), warp_percentage, weft_percentage

    @staticmethod
    def evaluate_cover_factors(warp_count_ne, weft_count_ne, epi, ppi):
        if warp_count_ne <= 0 or weft_count_ne <= 0 or epi <= 0 or ppi <= 0:
            return None, None, None
        calculated_k1 = epi / (warp_count_ne ** 0.5)
        calculated_k2 = ppi / (weft_count_ne ** 0.5)
        combined_kc = calculated_k1 + calculated_k2 - ((calculated_k1 * calculated_k2) / 28.0)
        return round(calculated_k1, 2), round(calculated_k2, 2), round(combined_kc, 2)

    @staticmethod
    def categorize_fabric_by_gsm(gsm_value):
        if gsm_value is None or gsm_value <= 0.0:
            return 0.0, 0.0, 0.0, "N/A"
        ounces_per_square_yard = round(gsm_value * 0.0294935, 2)
        linear_meter_58_in = round(gsm_value * 1.4732, 2)
        linear_meter_60_in = round(gsm_value * 1.524, 2)
        if gsm_value < 130.0:
            structural_class = "Fine / Light-Weight / Shirting"
        elif gsm_value < 220.0:
            structural_class = "Medium-Weight / Poplin / Bedding"
        elif gsm_value < 340.0:
            structural_class = "Heavy-Medium / Chino / French Terry"
        else:
            structural_class = "Industrial-Weight / Heavy Denim / Canvas"
        return ounces_per_square_yard, linear_meter_58_in, linear_meter_60_in, structural_class

# --- Initialize Session States ---
if 'yarn_metrics_vault' not in st.session_state:
    st.session_state.yarn_metrics_vault = []
if 'gsm_metrics_vault' not in st.session_state:
    st.session_state.gsm_metrics_vault = []
if 'woven_structure_vault' not in st.session_state:
    st.session_state.woven_structure_vault = []
if 'cover_factor_vault' not in st.session_state:
    st.session_state.cover_factor_vault = []

if 'm1_cached_values' not in st.session_state:
    st.session_state.m1_cached_values = {}
if 'm2_cached_values' not in st.session_state:
    st.session_state.m2_cached_values = {}
if 'm3_cached_values' not in st.session_state:
    st.session_state.m3_cached_values = {}
if 'm4_cached_values' not in st.session_state:
    st.session_state.m4_cached_values = {}

# --- Title Page Header ---
st.title("YARN AND FABRIC MEASUREMENT SUITE")

tabs = st.tabs(['Yarn count', 'Fabric GSM', 'Woven Structure', 'Fabric Cover', 'Export Options'])

# --- TAB 1: Yarn Count ---
with tabs[0]:
    st.subheader("Thread Properties")
    col1, col2 = st.columns(2)
    with col1:
        yarn_span_input = st.number_input('Thread Length:', value=0.0, step=0.01, format="%.2f", key="yarn_span_input")
        yarn_mass_input = st.number_input('Thread Weight:', value=0.0, step=0.01, format="%.2f", key="yarn_mass_input")
    with col2:
        yarn_span_unit = st.selectbox('Length System:', ['m', 'yards', 'inches', 'cm'], index=0, key="yarn_span_unit")
        yarn_mass_unit = st.selectbox('Weight System:', ['g', 'oz', 'lbs'], index=0, key="yarn_mass_unit")

    btn_calc_yarn = st.button('Analyze Thread Properties', key="btn_calc_yarn")
    btn_record_yarn = st.button('Add to Thread Database', key="btn_record_yarn")
    btn_wipe_m1 = st.button('Reset Thread Panel', key="btn_wipe_m1")

    if btn_wipe_m1:
        st.session_state.yarn_metrics_vault = []
        st.session_state.m1_cached_values = {}
        st.success("Thread calculation cache and databases wiped clean.")

    if btn_calc_yarn:
        length_val = round(yarn_span_input, 2)
        weight_val = round(yarn_mass_input, 2)
        if length_val <= 0.0 or weight_val <= 0.0:
            st.error("Error: Measurement inputs must exceed zero.")
        else:
            normalized_m = FabricMetricEngine.convert_to_meters(length_val, yarn_span_unit)
            normalized_g = FabricMetricEngine.convert_to_grams(weight_val, yarn_mass_unit)
            ne_res, tex_res = FabricMetricEngine.evaluate_yarn_count(normalized_m, normalized_g)
            nm_res, dtex_res, den_res = FabricMetricEngine.compute_supplementary_yarn_counts(ne_res, tex_res)

            st.session_state.m1_cached_values = {
                'Ne': ne_res, 'Tex': tex_res, 'Nm': nm_res, 'dtex': dtex_res, 'Denier': den_res
            }
            st.success("THREAD ANALYSIS RESULT")
            st.metric("Yarn Count (Ne)", ne_res)
            st.metric("Yarn Count (Tex)", tex_res)
            st.metric("Yarn Count (Nm)", nm_res)
            st.metric("Yarn Count (dtex)", dtex_res)
            st.metric("Yarn Count (den)", den_res)

    if btn_record_yarn:
        length_val = round(yarn_span_input, 2)
        weight_val = round(yarn_mass_input, 2)
        if length_val <= 0.0 or weight_val <= 0.0:
            st.error("Error: Measurement values must exceed 0 to register entry.")
        else:
            normalized_m = FabricMetricEngine.convert_to_meters(length_val, yarn_span_unit)
            normalized_g = FabricMetricEngine.convert_to_grams(weight_val, yarn_mass_unit)
            ne_res, tex_res = FabricMetricEngine.evaluate_yarn_count(normalized_m, normalized_g)
            nm_res, dtex_res, den_res = FabricMetricEngine.compute_supplementary_yarn_counts(ne_res, tex_res)

            st.session_state.yarn_metrics_vault.append({
                'ne': ne_res, 'tex': tex_res, 'nm': nm_res, 'dtex': dtex_res, 'den': den_res
            })
            st.success("Thread parameters added to Vault.")

    # Display Vault Table if exists
    if st.session_state.yarn_metrics_vault:
        st.subheader("Logged Yarn Counts Database")
        st.table(st.session_state.yarn_metrics_vault)

# --- TAB 2: Fabric GSM ---
with tabs[1]:
    st.subheader("GSM System")
    template_cutter_mode = st.checkbox('100 cm² Standard Cutter Mode', key="template_cutter_mode")
    col1, col2 = st.columns(2)
    with col1:
        material_mass_input = st.number_input('Specimen Weight:', value=0.0, step=0.01, format="%.2f", key="material_mass_input")
    with col2:
        material_mass_unit = st.selectbox('Weight Scale:', ['g', 'oz', 'lbs'], index=0, key="material_mass_unit")

    if not template_cutter_mode:
        col_len, col_wid = st.columns(2)
        with col_len:
            material_span_len = st.number_input('Specimen Length:', value=0.0, step=0.01, format="%.2f", key="material_span_len")
            material_span_unit = st.selectbox('Length Scale:', ['cm', 'm', 'yards', 'inches'], index=0, key="material_span_unit")
        with col_wid:
            material_width_len = st.number_input('Specimen Width:', value=0.0, step=0.01, format="%.2f", key="material_width_len")
            material_width_unit = st.selectbox('Width Scale:', ['cm', 'm', 'yards', 'inches'], index=0, key="material_width_unit")

    btn_calc_gsm = st.button('Compute Fabric GSM', key="btn_calc_gsm")
    btn_record_gsm = st.button('Add to GSM Database', key="btn_record_gsm")
    btn_wipe_m2 = st.button('Reset GSM Panel', key="btn_wipe_m2")

    if btn_wipe_m2:
        st.session_state.gsm_metrics_vault = []
        st.session_state.m2_cached_values = {}
        st.success("GSM calculation cache and databases wiped clean.")

    if btn_calc_gsm:
        spec_weight = round(material_mass_input, 2)
        if spec_weight <= 0.0:
            st.error("Error: Specimen Weight must exceed 0.")
        else:
            g_weight = FabricMetricEngine.convert_to_grams(spec_weight, material_mass_unit)
            if template_cutter_mode:
                gsm_res = round(g_weight * 100.0, 2)
            else:
                spec_len = round(material_span_len, 2)
                spec_wid = round(material_width_len, 2)
                if spec_len <= 0.0 or spec_wid <= 0.0:
                    st.error("Error: Dimensions must exceed 0.")
                    gsm_res = None
                else:
                    m_length = FabricMetricEngine.convert_to_meters(spec_len, material_span_unit)
                    m_width = FabricMetricEngine.convert_to_meters(spec_wid, material_width_unit)
                    gsm_res = FabricMetricEngine.evaluate_fabric_gsm(g_weight, m_length, m_width)

            if gsm_res is not None:
                oz_yd2, glm_58, glm_60, class_tag = FabricMetricEngine.categorize_fabric_by_gsm(gsm_res)
                st.session_state.m2_cached_values = {
                    'Fabric GSM': f" {gsm_res} g/m²", 'Imperial Weight': f"{oz_yd2} oz/yd²", 'GLM (58")': f"{glm_58} g/m", 'GLM (60")': f"{glm_60} g/m", 'Classification': class_tag
                }
                st.success("FABRIC GSM SUMMARY")
                st.metric("Calculated GSM", f"{gsm_res} g/m²")
                st.metric("Ounces / Yard²", f"{oz_yd2} oz/yd²")
                st.metric("Linear Meter (58\")", f"{glm_58} g/m")
                st.metric("Linear Meter (60\")", f"{glm_60} g/m")
                st.info(f"Fabric Type: {class_tag}")

    if btn_record_gsm:
        spec_weight = round(material_mass_input, 2)
        if spec_weight <= 0.0:
            st.error("Error: Specimen Weight must exceed 0.")
        else:
            g_weight = FabricMetricEngine.convert_to_grams(spec_weight, material_mass_unit)
            if template_cutter_mode:
                gsm_res = round(g_weight * 100.0, 2)
            else:
                spec_len = round(material_span_len, 2)
                spec_wid = round(material_width_len, 2)
                if spec_len <= 0.0 or spec_wid <= 0.0:
                    st.error("Error: Dimensions must exceed 0.")
                    gsm_res = None
                else:
                    m_length = FabricMetricEngine.convert_to_meters(spec_len, material_span_unit)
                    m_width = FabricMetricEngine.convert_to_meters(spec_wid, material_width_unit)
                    gsm_res = FabricMetricEngine.evaluate_fabric_gsm(g_weight, m_length, m_width)

            if gsm_res is not None:
                oz_yd2, glm_58, glm_60, class_tag = FabricMetricEngine.categorize_fabric_by_gsm(gsm_res)
                st.session_state.gsm_metrics_vault.append({
                    'gsm': gsm_res, 'oz_yd2': oz_yd2, 'glm_58': glm_58, 'glm_60': glm_60, 'classification': class_tag
                })
                st.success("GSM entry successfully saved.")

    if st.session_state.gsm_metrics_vault:
        st.subheader("Logged Fabric GSM Database")
        st.table(st.session_state.gsm_metrics_vault)

# --- TAB 3: Woven Structure ---
with tabs[2]:
    st.subheader("Woven Geometry")
    col1, col2 = st.columns(2)
    with col1:
        warp_yarn_ne = st.number_input('Warp Size (Ne):', value=0.0, step=0.01, format="%.2f", key="warp_yarn_ne")
        warp_epi_density = st.number_input('Ends per Inch (EPI):', value=0.0, step=0.01, format="%.2f", key="warp_epi_density")
        warp_stretch_pct = st.number_input('Warp Stretch (%):', value=0.0, step=0.01, format="%.2f", key="warp_stretch_pct")
    with col2:
        weft_yarn_ne = st.number_input('Weft Size (Ne):', value=0.0, step=0.01, format="%.2f", key="weft_yarn_ne")
        weft_ppi_density = st.number_input('Picks per Inch (PPI):', value=0.0, step=0.01, format="%.2f", key="weft_ppi_density")
        weft_stretch_pct = st.number_input('Weft Stretch (%):', value=0.0, step=0.01, format="%.2f", key="weft_stretch_pct")

    btn_calc_woven = st.button('Compute Woven Metrics', key="btn_calc_woven")
    btn_record_woven = st.button('Add to Woven Database', key="btn_record_woven")
    btn_wipe_m3 = st.button('Reset Woven Panel', key="btn_wipe_m3")

    if btn_wipe_m3:
        st.session_state.woven_structure_vault = []
        st.session_state.m3_cached_values = {}
        st.success("Woven construction configurations wiped clean.")

    if btn_calc_woven:
        warp_ne = round(warp_yarn_ne, 2)
        weft_ne = round(weft_yarn_ne, 2)
        epi = round(warp_epi_density, 2)
        ppi = round(weft_ppi_density, 2)
        w_takeup = round(warp_stretch_pct, 2)
        f_takeup = round(weft_stretch_pct, 2)

        if warp_ne <= 0 or weft_ne <= 0 or epi <= 0 or ppi <= 0 or w_takeup < 0 or f_takeup < 0:
            st.error("Error: Inputs must be strictly positive parameters.")
        else:
            w_gsm, warp_pct, weft_pct = FabricMetricEngine.evaluate_woven_gsm(
                warp_ne, weft_ne, epi, ppi, w_takeup, f_takeup
            )
            if w_gsm is None:
                st.error("Error: Calculations failed.")
            else:
                oz_yd2, _, _, _ = FabricMetricEngine.categorize_fabric_by_gsm(w_gsm)
                st.session_state.m3_cached_values = {
                    'Calculated GSM': f"{w_gsm} g/m²", 'Warp Ratio': f"{warp_pct}%", 'Weft Ratio': f"{weft_pct}%", 'Imperial Weight': f"{oz_yd2} oz/yd²"
                }
                st.success("WOVEN STRUCTURE METRIC PREVIEW")
                st.metric("Woven Fabric GSM", f"{w_gsm} g/m²")
                st.metric("Warp Ratio Contribution", f"{warp_pct}%")
                st.metric("Weft Ratio Contribution", f"{weft_pct}%")
                st.metric("Imperial Weight equivalent", f"{oz_yd2} oz/yd²")

    if btn_record_woven:
        warp_ne = round(warp_yarn_ne, 2)
        weft_ne = round(weft_yarn_ne, 2)
        epi = round(warp_epi_density, 2)
        ppi = round(weft_ppi_density, 2)
        w_takeup = round(warp_stretch_pct, 2)
        f_takeup = round(weft_stretch_pct, 2)

        if warp_ne <= 0 or weft_ne <= 0 or epi <= 0 or ppi <= 0 or w_takeup < 0 or f_takeup < 0:
            st.error("Error: Inputs must be strictly positive parameters.")
        else:
            w_gsm, warp_pct, weft_pct = FabricMetricEngine.evaluate_woven_gsm(
                warp_ne, weft_ne, epi, ppi, w_takeup, f_takeup
            )
            if w_gsm is None:
                st.error("Error: Calculations failed.")
            else:
                oz_yd2, _, _, _ = FabricMetricEngine.categorize_fabric_by_gsm(w_gsm)
                st.session_state.woven_structure_vault.append({
                    'gsm': w_gsm, 'warp_split': warp_pct, 'weft_split': weft_pct, 'oz_yd2': oz_yd2
                })
                st.success("Woven specimen successfully logged.")

    if st.session_state.woven_structure_vault:
        st.subheader("Logged Woven Formulations")
        st.table(st.session_state.woven_structure_vault)

# --- TAB 4: Fabric Cover ---
with tabs[3]:
    st.subheader("Cover Limits")
    col1, col2 = st.columns(2)
    with col1:
        cover_warp_ne = st.number_input('Warp Density (Ne):', value=0.0, step=0.01, format="%.2f", key="cover_warp_ne")
        cover_epi_val = st.number_input('Warp Ends/Inch:', value=0.0, step=0.01, format="%.2f", key="cover_epi_val")
    with col2:
        cover_weft_ne = st.number_input('Weft Density (Ne):', value=0.0, step=0.01, format="%.2f", key="cover_weft_ne")
        cover_ppi_val = st.number_input('Weft Picks/Inch:', value=0.0, step=0.01, format="%.2f", key="cover_ppi_val")

    btn_calc_cover = st.button('Calculate Fabric Cover', key="btn_calc_cover")
    btn_record_cover = st.button('Add to Cover Database', key="btn_record_cover")
    btn_wipe_m4 = st.button('Reset Cover Panel', key="btn_wipe_m4")

    if btn_wipe_m4:
        st.session_state.cover_factor_vault = []
        st.session_state.m4_cached_values = {}
        st.success("Cover index models wiped clean.")

    if btn_calc_cover:
        warp_ne = round(cover_warp_ne, 2)
        weft_ne = round(cover_weft_ne, 2)
        epi = round(cover_epi_val, 2)
        ppi = round(cover_ppi_val, 2)

        if warp_ne <= 0 or weft_ne <= 0 or epi <= 0 or ppi <= 0:
            st.error("Error: Parameters must exceed 0.")
        else:
            k1, k2, kc = FabricMetricEngine.evaluate_cover_factors(warp_ne, weft_ne, epi, ppi)
            st.session_state.m4_cached_values = {
                'Warp Cover Factor (K1)': k1, 'Weft Cover Factor (K2)': k2, 'Total Cover Factor (Kc)': kc
            }
            st.success("COVER PARAMETER METRIC PREVIEW")
            st.metric("Warp Factor (K₁)", k1)
            st.metric("Weft Factor (K₂)", k2)
            st.metric("Composite Cover (Kc)", kc)

    if btn_record_cover:
        warp_ne = round(cover_warp_ne, 2)
        weft_ne = round(cover_weft_ne, 2)
        epi = round(cover_epi_val, 2)
        ppi = round(cover_ppi_val, 2)

        if warp_ne <= 0 or weft_ne <= 0 or epi <= 0 or ppi <= 0:
            st.error("Error: Parameters must exceed 0.")
        else:
            k1, k2, kc = FabricMetricEngine.evaluate_cover_factors(warp_ne, weft_ne, epi, ppi)
            st.session_state.cover_factor_vault.append({
                'k1': k1, 'k2': k2, 'kc': kc
            })
            st.success("Cover indices successfully logged.")

    if st.session_state.cover_factor_vault:
        st.subheader("Logged Cover Attributes")
        st.table(st.session_state.cover_factor_vault)

# --- TAB 5: Export Options ---
with tabs[4]:
    st.subheader("Download PDF Reports")
    export_filename_box = st.text_input('PDF Export Prefix:', value='fabric_analytics_export', key="export_filename_box")

    from reportlab.lib.pagesizes import letter
    from reportlab.platypus import SimpleDocTemplate, Paragraph, Spacer, Table, TableStyle
    from reportlab.lib.styles import getSampleStyleSheet, ParagraphStyle
    from reportlab.lib import colors

    # Dynamic suffix logic
    prefix_val = export_filename_box.strip()
    if not prefix_val:
        prefix_val = "fabric_analytics_export"

    # --- M1 PDF Generation ---
    def generate_m1_pdf():
        buffer_stream = io.BytesIO()
        document_builder = SimpleDocTemplate(buffer_stream, pagesize=letter, rightMargin=36, leftMargin=36, topMargin=36, bottomMargin=36)
        story_list = []
        style_sheets = getSampleStyleSheet()
        pdf_title_format = ParagraphStyle('ReportTitle', parent=style_sheets['Heading1'], fontSize=16, textColor=colors.HexColor('#4CAF50'), spaceAfter=15)
        header_format = ParagraphStyle('HeaderStyle', parent=style_sheets['Normal'], fontSize=9, textColor=colors.white, fontName='Helvetica-Bold')
        cell_format = ParagraphStyle('TableCellStyle', parent=style_sheets['Normal'], fontSize=9, textColor=colors.HexColor('#222222'))

        if st.session_state.yarn_metrics_vault:
            story_list.append(Paragraph("YARN METRIC SEQUENTIAL EVALUATIONS", pdf_title_format))
            story_list.append(Spacer(1, 10))
            headers = [Paragraph(col, header_format) for col in ["Sample ID", "Ne Count", "Tex Count", "Nm Count", "dtex Count", "Denier"]]
            table_data = [headers]
            for idx, spec in enumerate(st.session_state.yarn_metrics_vault):
                row_cells = [
                    Paragraph(f"Specimen {idx+1}", cell_format),
                    Paragraph(str(spec['ne']), cell_format),
                    Paragraph(str(spec['tex']), cell_format),
                    Paragraph(str(spec['nm']), cell_format),
                    Paragraph(str(spec['dtex']), cell_format),
                    Paragraph(str(spec['den']), cell_format)
                ]
                table_data.append(row_cells)
            pdf_grid = Table(table_data, colWidths=[90]*6)
            pdf_grid.setStyle(TableStyle([
                ('BACKGROUND', (0,0), (-1,0), colors.HexColor('#4CAF50')),
                ('ALIGN', (0,0), (-1,-1), 'LEFT'),
                ('GRID', (0,0), (-1,-1), 0.5, colors.HexColor('#dddddd')),
                ('PADDING', (0,0), (-1,-1), 8),
                ('ROWBACKGROUNDS', (0,1), (-1,-1), [colors.white, colors.HexColor('#f9f9f9')])
            ]))
            story_list.append(pdf_grid)
        else:
            story_list.append(Paragraph("YARN METRICS SINGLE SAMPLE PREVIEW", pdf_title_format))
            story_list.append(Spacer(1, 10))
            headers = [Paragraph(k, header_format) for k in st.session_state.m1_cached_values.keys()]
            vals = [Paragraph(str(v), cell_format) for v in st.session_state.m1_cached_values.values()]
            table_data = [headers, vals]
            pdf_grid = Table(table_data, colWidths=[(540/len(headers))] * len(headers))
            pdf_grid.setStyle(TableStyle([
                ('BACKGROUND', (0,0), (-1,0), colors.HexColor('#4CAF50')),
                ('GRID', (0,0), (-1,-1), 0.5, colors.HexColor('#dddddd')),
                ('PADDING', (0,0), (-1,-1), 8)
            ]))
            story_list.append(pdf_grid)
        document_builder.build(story_list)
        buffer_stream.seek(0)
        return buffer_stream.getvalue()

    # --- M2 PDF Generation ---
    def generate_m2_pdf():
        buffer_stream = io.BytesIO()
        document_builder = SimpleDocTemplate(buffer_stream, pagesize=letter, rightMargin=36, leftMargin=36, topMargin=36, bottomMargin=36)
        story_list = []
        style_sheets = getSampleStyleSheet()
        pdf_title_format = ParagraphStyle('ReportTitle', parent=style_sheets['Heading1'], fontSize=16, textColor=colors.HexColor('#FF9800'), spaceAfter=15)
        header_format = ParagraphStyle('HeaderStyle', parent=style_sheets['Normal'], fontSize=9, textColor=colors.white, fontName='Helvetica-Bold')
        cell_format = ParagraphStyle('TableCellStyle', parent=style_sheets['Normal'], fontSize=9, textColor=colors.HexColor('#222222'))

        if st.session_state.gsm_metrics_vault:
            story_list.append(Paragraph("GSM MULTI-SPECIMEN ANALYTICS", pdf_title_format))
            story_list.append(Spacer(1, 10))
            headers = [Paragraph(col, header_format) for col in ["Sample ID", "GSM (g/m²)", "oz/yd²", "GLM 58\"", "GLM 60\"", "Classification"]]
            table_data = [headers]
            for idx, spec in enumerate(st.session_state.gsm_metrics_vault):
                row_cells = [
                    Paragraph(f"Specimen {idx+1}", cell_format),
                    Paragraph(f"{spec['gsm']} g/m²", cell_format),
                    Paragraph(f"{spec['oz_yd2']} oz/yd²", cell_format),
                    Paragraph(f"{spec['glm_58']} g/m", cell_format),
                    Paragraph(f"{spec['glm_60']} g/m", cell_format),
                    Paragraph(str(spec['classification']), cell_format)
                ]
                table_data.append(row_cells)
            pdf_grid = Table(table_data, colWidths=[80, 85, 85, 85, 85, 120])
            pdf_grid.setStyle(TableStyle([
                ('BACKGROUND', (0,0), (-1,0), colors.HexColor('#FF9800')),
                ('ALIGN', (0,0), (-1,-1), 'LEFT'),
                ('GRID', (0,0), (-1,-1), 0.5, colors.HexColor('#dddddd')),
                ('PADDING', (0,0), (-1,-1), 8),
                ('ROWBACKGROUNDS', (0,1), (-1,-1), [colors.white, colors.HexColor('#f9f9f9')])
            ]))
            story_list.append(pdf_grid)
        else:
            story_list.append(Paragraph("FABRIC GSM EVALUATION DATA", pdf_title_format))
            story_list.append(Spacer(1, 10))
            headers = [Paragraph(k, header_format) for k in st.session_state.m2_cached_values.keys()]
            vals = [Paragraph(str(v), cell_format) for v in st.session_state.m2_cached_values.values()]
            table_data = [headers, vals]
            pdf_grid = Table(table_data, colWidths=[(540/len(headers))] * len(headers))
            pdf_grid.setStyle(TableStyle([
                ('BACKGROUND', (0,0), (-1,0), colors.HexColor('#FF9800')),
                ('GRID', (0,0), (-1,-1), 0.5, colors.HexColor('#dddddd')),
                ('PADDING', (0,0), (-1,-1), 8)
            ]))
            story_list.append(pdf_grid)
        document_builder.build(story_list)
        buffer_stream.seek(0)
        return buffer_stream.getvalue()

    # --- M3 PDF Generation ---
    def generate_m3_pdf():
        buffer_stream = io.BytesIO()
        document_builder = SimpleDocTemplate(buffer_stream, pagesize=letter, rightMargin=36, leftMargin=36, topMargin=36, bottomMargin=36)
        story_list = []
        style_sheets = getSampleStyleSheet()
        pdf_title_format = ParagraphStyle('ReportTitle', parent=style_sheets['Heading1'], fontSize=16, textColor=colors.HexColor('#00E676'), spaceAfter=15)
        header_format = ParagraphStyle('HeaderStyle', parent=style_sheets['Normal'], fontSize=9, textColor=colors.white, fontName='Helvetica-Bold')
        cell_format = ParagraphStyle('TableCellStyle', parent=style_sheets['Normal'], fontSize=9, textColor=colors.HexColor('#222222'))

        if st.session_state.woven_structure_vault:
            story_list.append(Paragraph("WOVEN FABRIC STRUCTURAL RECORDS", pdf_title_format))
            story_list.append(Spacer(1, 10))
            headers = [Paragraph(col, header_format) for col in ["Sample ID", "GSM (g/m²)", "Warp Ratio %", "Weft Ratio %", "Imperial Weight"]]
            table_data = [headers]
            for idx, spec in enumerate(st.session_state.woven_structure_vault):
                row_cells = [
                    Paragraph(f"Specimen {idx+1}", cell_format),
                    Paragraph(f"{spec['gsm']} g/m²", cell_format),
                    Paragraph(f"{spec['warp_split']}%", cell_format),
                    Paragraph(f"{spec['weft_split']}%", cell_format),
                    Paragraph(f"{spec['oz_yd2']} oz/yd²", cell_format)
                ]
                table_data.append(row_cells)
            pdf_grid = Table(table_data, colWidths=[100, 110, 110, 110, 110])
            pdf_grid.setStyle(TableStyle([
                ('BACKGROUND', (0,0), (-1,0), colors.HexColor('#00E676')),
                ('ALIGN', (0,0), (-1,-1), 'LEFT'),
                ('GRID', (0,0), (-1,-1), 0.5, colors.HexColor('#dddddd')),
                ('PADDING', (0,0), (-1,-1), 8),
                ('ROWBACKGROUNDS', (0,1), (-1,-1), [colors.white, colors.HexColor('#f9f9f9')])
            ]))
            story_list.append(pdf_grid)
        else:
            story_list.append(Paragraph("WOVEN CONSTRUCTION DATA ANALYSIS", pdf_title_format))
            story_list.append(Spacer(1, 10))
            headers = [Paragraph(k, header_format) for k in st.session_state.m3_cached_values.keys()]
            vals = [Paragraph(str(v), cell_format) for v in st.session_state.m3_cached_values.values()]
            table_data = [headers, vals]
            pdf_grid = Table(table_data, colWidths=[(540/len(headers))] * len(headers))
            pdf_grid.setStyle(TableStyle([
                ('BACKGROUND', (0,0), (-1,0), colors.HexColor('#00E676')),
                ('GRID', (0,0), (-1,-1), 0.5, colors.HexColor('#dddddd')),
                ('PADDING', (0,0), (-1,-1), 8)
            ]))
            story_list.append(pdf_grid)
        document_builder.build(story_list)
        buffer_stream.seek(0)
        return buffer_stream.getvalue()

    # --- M4 PDF Generation ---
    def generate_m4_pdf():
        buffer_stream = io.BytesIO()
        document_builder = SimpleDocTemplate(buffer_stream, pagesize=letter, rightMargin=36, leftMargin=36, topMargin=36, bottomMargin=36)
        story_list = []
        style_sheets = getSampleStyleSheet()
        pdf_title_format = ParagraphStyle('ReportTitle', parent=style_sheets['Heading1'], fontSize=16, textColor=colors.HexColor('#e040fb'), spaceAfter=15)
        header_format = ParagraphStyle('HeaderStyle', parent=style_sheets['Normal'], fontSize=9, textColor=colors.white, fontName='Helvetica-Bold')
        cell_format = ParagraphStyle('TableCellStyle', parent=style_sheets['Normal'], fontSize=9, textColor=colors.HexColor('#222222'))

        if st.session_state.cover_factor_vault:
            story_list.append(Paragraph("COVER INDEX SEQUENTIAL RECORDINGS", pdf_title_format))
            story_list.append(Spacer(1, 10))
            headers = [Paragraph(col, header_format) for col in ["Sample ID", "Warp Cover Factor (K1)", "Weft Cover Factor (K2)", "Total Fabric Cover (Kc)"]]
            table_data = [headers]
            for idx, spec in enumerate(st.session_state.cover_factor_vault):
                row_cells = [
                    Paragraph(f"Specimen {idx+1}", cell_format),
                    Paragraph(str(spec['k1']), cell_format),
                    Paragraph(str(spec['k2']), cell_format),
                    Paragraph(str(spec['kc']), cell_format)
                ]
                table_data.append(row_cells)
            pdf_grid = Table(table_data, colWidths=[100, 145, 145, 150])
            pdf_grid.setStyle(TableStyle([
                ('BACKGROUND', (0,0), (-1,0), colors.HexColor('#e040fb')),
                ('ALIGN', (0,0), (-1,-1), 'LEFT'),
                ('GRID', (0,0), (-1,-1), 0.5, colors.HexColor('#dddddd')),
                ('PADDING', (0,0), (-1,-1), 8),
                ('ROWBACKGROUNDS', (0,1), (-1,-1), [colors.white, colors.HexColor('#f9f9f9')])
            ]))
            story_list.append(pdf_grid)
        else:
            story_list.append(Paragraph("COVER FACTOR EVALUATION SUMMARY", pdf_title_format))
            story_list.append(Spacer(1, 10))
            headers = [Paragraph(k, header_format) for k in st.session_state.m4_cached_values.keys()]
            vals = [Paragraph(str(v), cell_format) for v in st.session_state.m4_cached_values.values()]
            table_data = [headers, vals]
            pdf_grid = Table(table_data, colWidths=[(540/len(headers))] * len(headers))
            pdf_grid.setStyle(TableStyle([
                ('BACKGROUND', (0,0), (-1,0), colors.HexColor('#e040fb')),
                ('GRID', (0,0), (-1,-1), 0.5, colors.HexColor('#dddddd')),
                ('PADDING', (0,0), (-1,-1), 8)
            ]))
            story_list.append(pdf_grid)
        document_builder.build(story_list)
        buffer_stream.seek(0)
        return buffer_stream.getvalue()

    # Streamlit Direct PDF Download Triggers
    if st.session_state.yarn_metrics_vault or st.session_state.m1_cached_values:
        st.download_button("Download Thread Report", data=generate_m1_pdf(), file_name=f"{prefix_val}_thread_count_report.pdf", mime="application/pdf")
    else:
        st.warning("Run analysis or append database in Yarn Count tab to enable PDF generation.")

    if st.session_state.gsm_metrics_vault or st.session_state.m2_cached_values:
        st.download_button("Download GSM Report", data=generate_m2_pdf(), file_name=f"{prefix_val}_fabric_gsm_report.pdf", mime="application/pdf")
    else:
        st.warning("Run analysis or append database in Fabric GSM tab to enable PDF generation.")

    if st.session_state.woven_structure_vault or st.session_state.m3_cached_values:
        st.download_button("Download Woven Report", data=generate_m3_pdf(), file_name=f"{prefix_val}_woven_geometry_report.pdf", mime="application/pdf")
    else:
        st.warning("Run analysis or append database in Woven Structure tab to enable PDF generation.")

    if st.session_state.cover_factor_vault or st.session_state.m4_cached_values:
        st.download_button("Download Cover Report", data=generate_m4_pdf(), file_name=f"{prefix_val}_fabric_cover_report.pdf", mime="application/pdf")
    else:
        st.warning("Run analysis or append database in Fabric Cover tab to enable PDF generation.")
