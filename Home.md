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

    private void outputNiSenryo(List<K040KenshinListItem> k040NiSenryoList, XSSFSheet sheet) throws Exception {

    	// 変数の初期化
		int rowIdx = 0;
		int colIdx = 0;
		String compareKey = "";
		LibXSSFWorkbook libWorkbook = new LibXSSFWorkbook();

		// データ開始行
		rowIdx = START_ROW_IDX_NISENRYO;
		// データ開始列
//		colIdx = START_COL_IDX_NISENRYO;

		// TODO
		if (k040NiSenryoList.size() > 0) {
			// TODO
	    	compareKey = k040NiSenryoList.get(0).fullname + k040NiSenryoList.get(0).kosinName;
		}

    	// 同一の入力者と対象者のデータ件数
    	int dataCnt = 0;

    	for (K040KenshinListItem k040NiSenryo : k040NiSenryoList) {

    		// 出力件数を累加
    		dataCnt++;
    		// 入力者毎と対象者毎
    		// TODO
    		String currentKey = k040NiSenryo.fullname + k040NiSenryo.kosinName;
    		// 入力者もしくは対象者が変わる場合
    		if (!compareKey.equals(currentKey)) {
    			// 項目タイトルごとコピー
				copyRows(sheet, START_ROW_IDX_NISENRYO, START_ROW_IDX_NISENRYO + 2 + PAGE_SIZE_NISENRYO,
						rowIdx);
				// TODO 明細行内容をクリア
				clearRowsContent(sheet, rowIdx + 3, rowIdx + 2 + PAGE_SIZE_NISENRYO);
				// 改ページ印刷を設定
				sheet.setRowBreak(rowIdx - 1);
    			// 出力件数を初期化
				dataCnt = 1;
				// 比較用の文字列を更新
				compareKey = currentKey;
    		}

    		// 同一の入力者と対象者の場合、且つ出力件数が毎ページの最大表示数を超える場合
    		if (dataCnt > 27) {
    			// 明細行タイトルごとコピー
				copyRows(sheet, START_ROW_IDX_NISENRYO + 2 , START_ROW_IDX_NISENRYO + 2 + PAGE_SIZE_NISENRYO,
						rowIdx);
				// TODO 明細行内容をクリア
				clearRowsContent(sheet, rowIdx + 1, rowIdx + PAGE_SIZE_NISENRYO);
				// 改ページ印刷を設定
				sheet.setRowBreak(rowIdx - 1);

    			// 改ページの出力開始行へ行く
				rowIdx = rowIdx + 1;
    		}

    		// 入力者毎と対象者毎の一番目のデータの場合
    		if (dataCnt == 1) {
    			// 項目タイトルの出力行へ行く
				rowIdx = rowIdx + 1;

    			// 管理番号（中登）
    			libWorkbook.setCellValue(sheet, rowIdx, colIdx++, k040NiSenryo.chutoNo);
    			// 氏名
    			libWorkbook.setCellValue(sheet, rowIdx, colIdx++, k040NiSenryo.fullname);
    			// TODO

        		// 明細出力の開始行へ行く
        		rowIdx = rowIdx + 2;

        		// 次の出力開始列を初期化
    			colIdx = START_COL_IDX_NISENRYO;
    		}

    		// 明細行を出力
			// 実施年月
			libWorkbook.setCellValue(sheet, rowIdx, colIdx++, k040NiSenryo.chutoNo);
			// 日付
			libWorkbook.setCellValue(sheet, rowIdx, colIdx++, k040NiSenryo.chutoNo);
			// TODO

			// 次の出力行へ行く
			rowIdx++;
    		// 次の出力開始列を初期化
			colIdx = START_COL_IDX_NISENRYO;
    	}
    }

	/** データ開始行（日線量）*/
	private static final int 	START_ROW_IDX_NISENRYO = 4;
	/** データ開始列（日線量）*/
	private static final int 	START_COL_IDX_NISENRYO = 0;
	/** 毎ページ表示データ明細数（日線量）*/
	private static final int PAGE_SIZE_NISENRYO = 27;