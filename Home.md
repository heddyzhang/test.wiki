		<div style="width:400px;background-color: red;">
			<div style="">
				<fieldset style="width: 350px;">
					<legend>グループ</legend>
					<p>dddd</p>
				</fieldset>
			</div>
			<div style="width: 150px;margin:5px auto;background-color: #03A9F4;">
				<html:button property="btnOutput" value="印刷"
					onclick=""
					style="height:25px;width:100px" />
			</div>
		</div>

    /**
     * 指定した行内容を空白になる
     * @param sheet
     * @param pStartRow
     * @param pEndRow
     * @param pPosition
     */
    public static void clearRowsContent(XSSFSheet sheet, int pStartRow, int pEndRow) {

		for (int i = pStartRow; i <= pEndRow; i++) {
			XSSFRow currentRow = sheet.getRow(i);

			Iterator<Cell> cellIterator = currentRow.iterator();

            while (cellIterator.hasNext()) {
                Cell currentCell = cellIterator.next();
                currentCell.setCellValue("");
            }
		}
    }