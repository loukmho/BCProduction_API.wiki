# BCAccount_API

## Module Sale
## ****************************************************************************************
## 1.BCArInvoice ขายสินค้า 
### Model
```
type ArInvoice struct {
	SaveFrom         int                     `json:"save_from" db:"SaveFrom"`
	Source           int                     `json:"source" db:"Source"`
	DocNo            string                  `json:"doc_no" db:"DocNo"`
	DocDate          string                  `json:"doc_date" db:"DocDate"`
	InvOutPutTax
	InvCustomer
	InvSaleMan
	CreatorCode      string                  `json:"creator_code" db:"CreatorCode"`
	CreateDateTime   string                  `json:"create_date_time" db:"CreateDateTime"`
	LastEditorCode   string                  `json:"last_editor_code" db:"LastEditorCode"`
	LastEditDateT    string                  `json:"last_edit_date_t" db:"LastEditDateT"`
	TaxType          int                     `json:"tax_type" db:"TaxType"`
	DepartCode       string                  `json:"depart_code" db:"DepartCode"`
	CreditDay        int                     `json:"credit_day" db:"CreditDay"`
	DeliveryDay      int                     `json:"delivery_day" db:"DeliveryDay"`
	DeliveryDate     string                  `json:"delivery_date" db:"DeliveryDate"`
	DueDate          string                  `json:"due_date" db:"DueDate"`
	PayBillDate      string                  `json:"pay_bill_date" db:"PayBillDate"`
	TaxRate          float64                 `json:"tax_rate" db:"TaxRate"`
	IsConfirm        int                     `json:"is_confirm" db:"IsConfirm"`
	MyDescription    string                  `json:"my_description" db:"MyDescription"`
	BillType         int                     `json:"bill_type" db:"BillType"`
	BillGroup        string                  `json:"bill_group" db:"BillGroup"`
	RefDocNo         string                  `json:"ref_doc_no" db:"RefDocNo"`
	DeliveryAddr     string                  `json:"delivery_addr" db:"DeliveryAddr"`
	ContactCode      string                  `json:"contact_code" db:"ContactCode"`
	SumOfItemAmount  float64                 `json:"sum_of_item_amount" db:"SumOfItemAmount"`
	DiscountWord     string                  `json:"discount_word" db:"DiscountWord"`
	DiscountAmount   float64                 `json:"discount_amount" db:"DiscountAmount"`
	AfterDiscount    float64                 `json:"after_discount" db:"AfterDiscount"`
	BeforeTaxAmount  float64                 `json:"before_tax_amount" db:"BeforeTaxAmount"`
	TaxAmount        float64                 `json:"tax_amount" db:"TaxAmount"`
	TotalAmount      float64                 `json:"total_amount" db:"TotalAmount"`
	ZeroTaxAmount    float64                 `json:"zero_tax_amount" db:"ZeroTaxAmount"`
	ExceptTaxAmount  float64                 `json:"except_tax_amount" db:"ExceptTaxAmount"`
	SumCashAmount    float64                 `json:"sum_cash_amount" db:"SumCashAmount"`
	SumChqAmount     float64                 `json:"sum_chq_amount" db:"SumChqAmount"`
	SumCreditAmount  float64                 `json:"sum_credit_amount" db:"SumCreditAmount"`
	SumBankAmount    float64                 `json:"sum_bank_amount" db:"SumBankAmount"`
	DepositIncTax    int                     `json:"deposit_inc_tax" db:"DepositIncTax"`
	SumOfDeposit1    float64                 `json:"sum_of_deposit_1" db:"SumOfDeposit1"`
	SumOfDeposit2    float64                 `json:"sum_of_deposit_2" db:"SumOfDeposit2"`
	SumOfWTax        float64                 `json:"sum_of_w_tax" db:"SumOfWTax"`
	NetDebtAmount    float64                 `json:"net_debt_amount" db:"NetDebtAmount"`
	HomeAmount       float64                 `json:"home_amount" db:"HomeAmount"`
	OtherIncome      float64                 `json:"other_income" db:"OtherIncome"`
	OtherExpense     float64                 `json:"other_expense" db:"OtherExpense"`
	ExcessAmount1    float64                 `json:"excess_amount_1" db:"ExcessAmount1"`
	ExcessAmount2    float64                 `json:"excess_amount_2" db:"ExcessAmount2"`
	BillBalance      float64                 `json:"bill_balance" db:"BillBalance"`
	CurrencyCode     string                  `json:"currency_code" db:"CurrencyCode"`
	ExchangeRate     float64                 `json:"exchange_rate" db:"ExchangeRate"`
	GLFormat         string                  `json:"gl_format" db:"GLFormat"`
	IsCancel         int                     `json:"is_cancel" db:"IsCancel"`
	IsCompleteSave   int                     `json:"is_complete_save" db:"IsCompleteSave"`
	AllocateCode     string                  `json:"allocate_code" db:"AllocateCode"`
	ProjectCode      string                  `json:"project_code" db:"ProjectCode"`
	RecurName        string                  `json:"recur_name" db:"RecurName"`
	ConfirmCode      string                  `json:"confirm_code" db:"ConfirmCode"`
	ConfirmDateTime  string                  `json:"confirm_date_time" db:"ConfirmDateTime"`
	CancelCode       string                  `json:"cancel_code" db:"CancelCode"`
	CancelDateTime   string                  `json:"cancel_date_time" db:"CancelDateTime"`
	IsConditionSend  int                     `json:"is_condition_send" db:"IsConditionSend"`
	PayBillAmount    float64                 `json:"pay_bill_amount" db:"PayBillAmount"`
	SORefNo          string                  `json:"so_ref_no" db:"SORefNo"`
	HoldingStatus    int                     `json:"holding_status" db:"HoldingStatus"`
	PosStatus        int                     `json:"pos_status" db:"PosStatus"`
	CreditBaseAmount float64                 `json:"credit_base_amount" db:"CreditBaseAmount"`
	UserCode         string                  `json:"user_code" db:"UserCode"`
	Pos
	ListInvRecMoney
	Subs             []*InvItem              `json:"subs"`
	Deps             []*ListInvArDepositUsed `json:"deps"`
	Cdcs             []*ListInvCreditCard    `json:"cdcs"`
	Chqs             []*ListInvChqIn         `json:"chqs"`
}

type InvOutPutTax struct {
	TaxNo    string `json:"tax_no" db:"TaxNo"`
	TaxDate  string `json:"tax_date" db:"TaxDate"`
	BookCode string `json:"book_code" db:"BookCode"`
}

type InvCustomer struct {
	ArCode string `json:"ar_code" db:"ArCode"`
	ArName string `json:"ar_name" db:"ArName"`
}

type InvSaleMan struct {
	SaleCode string `json:"sale_code" db:"SaleCode"`
	SaleName string `json:"sale_name" db:"SaleName"`
}

type Pos struct {
	ShiftCode     string  `json:"shiftcode" db:"ShiftCode"`
	CashierCode   string  `json:"cashier_code" db:"CashierCode"`
	ShiftNo       string  `json:"shift_no" db:"ShiftNo"`
	MachineNo     string  `json:"machine_no" db:"MachineNo"`
	MachineCode   string  `json:"machine_code" db:"MachineCode"`
	BillTime      string  `json:"bill_time" db:"BillTime"`
	CoupongAmount float64 `json:"coupong_amount" db:"CoupongAmount"`
	ChangeAmount  float64 `json:"change_amount" db:"ChangeAmount"`
	ChargeAmount  float64 `json:"charge_amount" db:"ChargeAmount"`
	GrandTotal    float64 `json:"grand_total" db:"GrandTotal"`
}

type InvItem struct {
	MyType          int     `json:"my_type" db:"MyType"`
	ItemCode        string  `json:"item_code" db:"ItemCode"`
	MyDescription   string  `json:"my_description" db:"MyDescription"`
	ItemName        string  `json:"item_name" db:"ItemName"`
	WHCode          string  `json:"wh_code" db:"WHCode"`
	ShelfCode       string  `json:"shelf_code" db:"ShelfCode"`
	CNQty           float64 `json:"cn_qty" db:"CNQty"`
	Qty             float64 `json:"qty" db:"Qty"`
	Price           float64 `json:"price" db:"Price"`
	DiscountWord    string  `json:"discount_word" db:"DiscountWord"`
	DiscountAmount  float64 `json:"discount_amount" db:"DiscountAmount"`
	Amount          float64 `json:"amount" db:"Amount"`
	NetAmount       float64 `json:"net_amount" db:"NetAmount"`
	HomeAmount      float64 `json:"home_amount" db:"HomeAmount"`
	SumOfCost       float64 `json:"sum_of_cost" db:"SumOfCost"`
	BalanceAmount   float64 `json:"balance_amount" db:"BalanceAmount"`
	UnitCode        string  `json:"unit_code" db:"UnitCode"`
	SORefNo         string  `json:"so_ref_no" db:"SORefNo"`
	PORefNo         string  `json:"po_ref_no" db:"PORefNo"`
	LineNumber      int     `json:"line_number" db:"LineNumber"`
	RefLineNumber   int     `json:"ref_line_number" db:"RefLineNumber"`
	IsCancel        int     `json:"is_cancel" db:"IsCancel"`
	BarCode         string  `json:"bar_code" db:"BarCode"`
	PosStatus       int     `json:"posstatus" db:"PosStatus"`
	IsConditionSend int     `json:"is_condition_send" db:"IsConditionSend"`
	AverageCost     float64 `json:"averagecost" db:"AverageCost"`
	LotNumber       string  `json:"lot_number" db:"LotNumber"`
	StockType       int     `json:"stock_type" db:"StockType"`
	PackingRate1    float64 `json:"packing_rate_1" db:"PackingRate1"`
	PackingRate2    float64 `json:"packing_rate_2" db:"PackingRate2"`
}

type ListInvRecMoney struct {
	CreditType     string `json:"credit_type" db:"CreditType"`
	ConfirmNo      string `json:"confirm_no" db:"ConfirmNo"`
	CreditRefNo    string `json:"credit_ref_no" db:"CreditRefNo"`
	CreditDueDate  string `json:"credit_due_date" db:"CreditDueDate"`
	BankCode       string `json:"bank_code" db:"BookCode"`
	BankBranchCode string `json:"bank_branch_code" db:"BankBranchCode"`
	BankRefNo      string `json:"bank_ref_no" db:"BankRefNo"`
	TransBankDate  string `json:"trans_bank_date" db:"TransBankDate"`
	RefDate        string `json:"ref_date" db:"RefDate"`
}

type ListInvArDepositUsed struct {
	DepositNo  string  `json:"deposit_no" db:"DepositNo"`
	Balance    float64 `json:"balance" db:"Balance"`
	Amount     float64 `json:"amount" db:"Amount"`
	NetAmount  float64 `json:"net_amount" db:"NetAmount"`
	LineNumber int     `json:"line_number" db:"LineNumber"`
}

type ListInvChqIn struct {
	ChqNumber      string  `json:"chq_number" db:"ChqNumber"`
	BankCode       string  `json:"bank_code" db:"BankCode"`
	BankBranchCode string  `json:"bank_branch_code" db:"BankBranchCode"`
	BookNo         string  `json:"book_no" db:"BookNo"`
	ReceiveDate    string  `json:"receive_date" db:"ReceiveDate"`
	DueDate        string  `json:"due_date" db:"DueDate"`
	Status         int     `json:"status" db:"Status"`
	Amount         float64 `json:"amount" db:"Amount"`
	Balance        float64 `json:"balance" db:"Balance"`
	RefChqRowOrder int     `json:"ref_chq_row_order" db:"RefChqRowOrder"`
	StatusDate     string  `json:"status_date" db:"StatusDate"`
	StatusDocNo    string  `json:"status_doc_no" db:"StatusDocNo"`
}

type ListInvCreditCard struct {
	BankCode       string  `json:"bank_code" db:"BankCode"`
	CreditCardNo   string  `json:"credit_card_no" db:"CreditCardNo"`
	ReceiveDate    string  `json:"receive_date" db:"ReceiveDate"`
	DueDate        string  `json:"due_date" db:"DueDate"`
	BookNo         string  `json:"book_no" db:"BookNo"`
	Status         int     `json:"status" db:"Status"`
	StatusDate     string  `json:"status_date" db:"StatusDate"`
	StatusDocNo    string  `json:"status_doc_no" db:"StatusDocNo"`
	BankBranchCode string  `json:"bank_branch_code" db:"BankBranchCode"`
	Amount         float64 `json:"amount" db:"Amount"`
	MyDescription  string  `json:"my_description" db:"MyDescription"`
	CreditType     string  `json:"credit_type" db:"CreditType"`
	ConfirmNo      string  `json:"confirm_no" db:"ConfirmNo"`
	ChargeAmount   float64 `json:"charge_amount" db:"ChargeAmount"`
}
```	
### API 
### 1.1.InsertAndEditArInvoice
#### Type POST endpoint = http://localhost:8002/arinvoice
#### Request
```
{
        "doc_no": "CDO-610401-0001",
        "doc_date": "2018/04/02",
        "ar_code": "45040",
        "sale_code": "01",
        "user_code": "moo",
        "is_cancel":0,
        "tax_type": 1,
        "depart_code": "SALE",
        "my_description": "Test",
        "bill_type": 0,
        "ref_doc_no": "S01-SHV6104-0001",
        "sum_of_item_amount": 2500,
        "discount_word": "",
        "discount_amount": 0,
        "after_discount": 2500,
        "except_tax_amount": 0,
        "sum_cash_amount": 300,
        "sum_chq_amount": 800,
        "sum_credit_amount": 500,
        "sum_bank_amount": 700,
        "sum_of_deposit_1": 200,
        "is_condition_send": 0,
        "so_ref_no": "600107-0008",
        "shiftcode": "",
        "cashier_code": "",
        "shift_no": "",
        "machine_no": "",
        "machine_code": "",
        "bill_time": "",
        "credit_type": "MASTERCARD",
		"confirm_no":"1133",
		"credit_ref_no":"6721",
		"bank_code":"BBL",
		"bank_branch_code":"01",
		"credit_ref_no":"5678",
		"bank_ref_no":"533-0-03046-3",
        "subs": [
            {
                "my_type": 4,
                "item_code": "S20027",
                "my_description": "",
                "item_name": "พลาสติกโคน 9x10 มิล",
                "wh_code": "01",
                "shelf_code": "01",
                "qty": 500,
                "price": 7.75,
                "discount_word": "",
                "discount_amount": 0,
                "amount": 3875,
                "sum_of_cost": 2110,
                "unit_code": "ตัว",
                "so_ref_no": "SO600107-0008",
                "ref_line_number": 0,
                "bar_code": "",
                "is_condition_send": 0,
                "averagecost": 4.22,
                "packing_rate_1": 3
            },
            {
                "my_type": 4,
                "item_code": "S20028",
                "my_description": "",
                "item_name": "พลาสติกโคน 9x10 มิล",
                "wh_code": "01",
                "shelf_code": "01",
                "qty": 5,
                "price": 7.00,
                "discount_word": "",
                "discount_amount": 0,
                "amount": 35,
                "sum_of_cost": 21,
                "unit_code": "ตัว",
                "so_ref_no": "SO600107-0008",
                "ref_line_number": 0,
                "bar_code": "8852437100080",
                "is_condition_send": 0,
                "averagecost": 4.22,
                "packing_rate_1": 5
            }
        ],
        "deps":[
		        {
		        	"deposit_no":"DEP-Test-0001",
					"balance":100,
					"amount":100,
					"net_amount":100
		        },
		        		        {
		        	"deposit_no":"DEP-Test-0002",
					"balance":100,
					"amount":100,
					"net_amount":100
		        }
		],
	     "chqs":[{
			"chq_number":"55457",
			"bank_code":"BBL",      
			"bank_branch_code":"01",   
			"amount":1000       
		  }]
    }
```
Response
```
{
    "status": "success",
    "data": {
        "save_from": 1,
        "source": 6,
        "doc_no": "CDO-610401-0001",
        "doc_date": "2018/04/02",
        "tax_no": "CDO-610401-0001",
        "tax_date": "2018/04/02",
        "book_code": "03",
        "ar_code": "45040",
        "ar_name": "",
        "sale_code": "01",
        "sale_name": "",
        "creator_code": "",
        "create_date_time": "",
        "last_editor_code": "moo",
        "last_edit_date_t": "",
        "tax_type": 1,
        "depart_code": "SALE",
        "credit_day": 0,
        "delivery_day": 0,
        "delivery_date": "2018/04/02",
        "due_date": "2018/04/02",
        "pay_bill_date": "2018/04/02",
        "tax_rate": 7,
        "is_confirm": 0,
        "my_description": "Test",
        "bill_type": 0,
        "bill_group": "",
        "ref_doc_no": "S01-SHV6104-0001",
        "delivery_addr": "",
        "contact_code": "",
        "sum_of_item_amount": 2500,
        "discount_word": "",
        "discount_amount": 0,
        "after_discount": 2500,
        "before_tax_amount": 2149.53,
        "tax_amount": 150.47,
        "total_amount": 2300,
        "zero_tax_amount": 0,
        "except_tax_amount": 0,
        "sum_cash_amount": 300,
        "sum_chq_amount": 800,
        "sum_credit_amount": 500,
        "sum_bank_amount": 700,
        "deposit_inc_tax": 1,
        "sum_of_deposit_1": 200,
        "sum_of_deposit_2": 186.92,
        "sum_of_w_tax": 0,
        "net_debt_amount": 2300,
        "home_amount": 2300,
        "other_income": 0,
        "other_expense": 0,
        "excess_amount_1": 0,
        "excess_amount_2": 0,
        "bill_balance": 0,
        "currency_code": "",
        "exchange_rate": 1,
        "gl_format": "B01",
        "is_cancel": 0,
        "is_complete_save": 1,
        "allocate_code": "",
        "project_code": "",
        "recur_name": "",
        "confirm_code": "",
        "confirm_date_time": "",
        "cancel_code": "",
        "cancel_date_time": "",
        "is_condition_send": 0,
        "pay_bill_amount": 0,
        "so_ref_no": "600107-0008",
        "holding_status": 0,
        "pos_status": 0,
        "credit_base_amount": 0,
        "user_code": "moo",
        "shiftcode": "",
        "cashier_code": "",
        "shift_no": "",
        "machine_no": "",
        "machine_code": "",
        "bill_time": "",
        "coupong_amount": 0,
        "change_amount": 0,
        "charge_amount": 0,
        "grand_total": 0,
        "credit_type": "MASTERCARD",
        "cofirm_no": "1133",
        "credit_no": "6721",
        "credit_due_date": "2018/04/02",
        "bank_code": "BBL",
        "bank_branch_code": "01",
        "bank_ref_no": "533-0-03046-3",
        "trans_bank_date": "2018/04/02",
        "ref_date": "",
        "subs": [
            {
                "my_type": 4,
                "item_code": "S20027",
                "my_description": "",
                "item_name": "พลาสติกโคน 9x10 มิล",
                "wh_code": "01",
                "shelf_code": "01",
                "cn_qty": 500,
                "qty": 500,
                "price": 7.75,
                "discount_word": "",
                "discount_amount": 0,
                "amount": 3875,
                "net_amount": 3621.5,
                "home_amount": 3621.5,
                "sum_of_cost": 2110,
                "balance_amount": 3875,
                "unit_code": "ตัว",
                "so_ref_no": "SO600107-0008",
                "po_ref_no": "",
                "line_number": 0,
                "ref_line_number": 0,
                "is_cancel": 0,
                "bar_code": "",
                "posstatus": 0,
                "is_condition_send": 0,
                "averagecost": 4.22,
                "lot_number": "",
                "stock_type": 0,
                "packing_rate_1": 3,
                "packing_rate_2": 1
            },
            {
                "my_type": 4,
                "item_code": "S20028",
                "my_description": "",
                "item_name": "พลาสติกโคน 9x10 มิล",
                "wh_code": "01",
                "shelf_code": "01",
                "cn_qty": 5,
                "qty": 5,
                "price": 7,
                "discount_word": "",
                "discount_amount": 0,
                "amount": 35,
                "net_amount": 32.71,
                "home_amount": 32.71,
                "sum_of_cost": 21,
                "balance_amount": 35,
                "unit_code": "ตัว",
                "so_ref_no": "SO600107-0008",
                "po_ref_no": "",
                "line_number": 1,
                "ref_line_number": 0,
                "is_cancel": 0,
                "bar_code": "8852437100080",
                "posstatus": 0,
                "is_condition_send": 0,
                "averagecost": 4.22,
                "lot_number": "",
                "stock_type": 0,
                "packing_rate_1": 5,
                "packing_rate_2": 1
            }
        ],
        "deps": [
            {
                "deposit_no": "DEP-Test-0001",
                "balance": 100,
                "amount": 100,
                "net_amount": 100,
                "line_number": 0
            },
            {
                "deposit_no": "DEP-Test-0002",
                "balance": 100,
                "amount": 100,
                "net_amount": 100,
                "line_number": 1
            }
        ],
        "cdcs": null,
        "chqs": [
            {
                "chq_number": "55457",
                "bank_code": "BBL",
                "bank_branch_code": "01",
                "book_no": "",
                "receive_date": "2018/04/02",
                "due_date": "2018/04/02",
                "status": 0,
                "amount": 1000,
                "balance": 0,
                "ref_chq_row_order": 0,
                "status_date": "",
                "status_doc_no": ""
            }
        ]
    }
}
```
### 1.2.SearchArInvoiceByDocNo
#### Type GET endpoint = http://localhost:8002/arinvoice?docno=CDO-600107-0001
#### Reponse
```
{
    "status": "success",
    "data": {
        "save_from": 0,
        "source": 0,
        "doc_no": "CDO-600107-0001",
        "doc_date": "2017-01-07T00:00:00Z",
        "tax_no": "",
        "tax_date": "",
        "book_code": "",
        "ar_code": "AR-00692",
        "ar_name": "บริษัท กิตติวิบูลย์ จำกัด   (สำนักงานใหญ่)",
        "sale_code": "01",
        "sale_name": "ชนิดาพร เดชอุบ",
        "creator_code": "kae",
        "create_date_time": "2017-01-07T00:00:00Z",
        "last_editor_code": "",
        "last_edit_date_t": "",
        "tax_type": 2,
        "depart_code": "SALE",
        "credit_day": 0,
        "delivery_day": 0,
        "delivery_date": "1900-01-01T00:00:00Z",
        "due_date": "2017-01-07T00:00:00Z",
        "pay_bill_date": "2017-01-07T00:00:00Z",
        "tax_rate": 0,
        "is_confirm": 0,
        "my_description": "",
        "bill_type": 0,
        "bill_group": "",
        "ref_doc_no": "",
        "delivery_addr": "",
        "contact_code": "",
        "sum_of_item_amount": 3875,
        "discount_word": "",
        "discount_amount": 0,
        "after_discount": 3875,
        "before_tax_amount": 0,
        "tax_amount": 0,
        "total_amount": 3875,
        "zero_tax_amount": 3875,
        "except_tax_amount": 0,
        "sum_cash_amount": 3875,
        "sum_chq_amount": 0,
        "sum_credit_amount": 0,
        "sum_bank_amount": 0,
        "deposit_inc_tax": 1,
        "sum_of_deposit_1": 0,
        "sum_of_deposit_2": 0,
        "sum_of_w_tax": 0,
        "net_debt_amount": 3875,
        "home_amount": 3875,
        "other_income": 0,
        "other_expense": 0,
        "excess_amount_1": 0,
        "excess_amount_2": 0,
        "bill_balance": 0,
        "currency_code": "",
        "exchange_rate": 1,
        "gl_format": "B01",
        "is_cancel": 0,
        "is_complete_save": 1,
        "allocate_code": "",
        "project_code": "",
        "recur_name": "",
        "confirm_code": "",
        "confirm_date_time": "",
        "cancel_code": "",
        "cancel_date_time": "",
        "is_condition_send": 0,
        "pay_bill_amount": 0,
        "so_ref_no": "SO600107-0008",
        "holding_status": 0,
        "pos_status": 0,
        "credit_base_amount": 0,
        "user_code": "",
        "shiftcode": "",
        "cashier_code": "",
        "shift_no": "",
        "machine_no": "",
        "machine_code": "",
        "bill_time": "",
        "coupong_amount": 0,
        "change_amount": 0,
        "charge_amount": 0,
        "grand_total": 0,
        "credit_type": "",
        "cofirm_no": "",
        "credit_no": "",
        "credit_due_date": "1900-01-01T00:00:00Z",
        "bank_code": "",
        "bank_branch_code": "",
        "bank_ref_no": "",
        "trans_bank_date": "",
        "ref_date": "",
        "subs": [
            {
                "my_type": 4,
                "item_code": "S20027",
                "my_description": "",
                "item_name": "พลาสติกโคน 9x10 มิล",
                "wh_code": "01",
                "shelf_code": "01",
                "cn_qty": 500,
                "qty": 500,
                "price": 7.75,
                "discount_word": "",
                "discount_amount": 0,
                "amount": 3875,
                "net_amount": 3875,
                "home_amount": 3875,
                "sum_of_cost": 2110,
                "balance_amount": 3875,
                "unit_code": "ตัว",
                "so_ref_no": "SO600107-0008",
                "po_ref_no": "",
                "line_number": 0,
                "ref_line_number": 0,
                "is_cancel": 0,
                "bar_code": "",
                "posstatus": 0,
                "is_condition_send": 0,
                "averagecost": 4.22,
                "lot_number": "",
                "stock_type": 0,
                "packing_rate_1": 1,
                "packing_rate_2": 1
            }
        ],
        "deps": null,
        "cdcs": null,
        "chqs": null
    }
}
```
### 1.3.SearchArInvoiceByKeyword
#### Type GET endpoint = http://localhost:8002/arinvoices?keyword=CDO-601110-000
#### Reponse
```
{
    "status": "success",
    "data": [
        {
            "save_from": 0,
            "source": 0,
            "doc_no": "CDO-601110-0003",
            "doc_date": "2017-11-10T00:00:00Z",
            "tax_no": "CDO-601110-0001",
            "tax_date": "",
            "book_code": "",
            "ar_code": "00",
            "ar_name": "ลูกค้าเงินสด",
            "sale_code": "02",
            "sale_name": "นพดล กันทา",
            "creator_code": "sale",
            "create_date_time": "2017-11-10T09:43:05Z",
            "last_editor_code": "",
            "last_edit_date_t": "",
            "tax_type": 2,
            "depart_code": "SALE",
            "credit_day": 0,
            "delivery_day": 0,
            "delivery_date": "1900-01-01T00:00:00Z",
            "due_date": "2017-11-10T00:00:00Z",
            "pay_bill_date": "2017-11-10T00:00:00Z",
            "tax_rate": 0,
            "is_confirm": 0,
            "my_description": "",
            "bill_type": 0,
            "bill_group": "",
            "ref_doc_no": "",
            "delivery_addr": "",
            "contact_code": "",
            "sum_of_item_amount": 480,
            "discount_word": "",
            "discount_amount": 0,
            "after_discount": 480,
            "before_tax_amount": 0,
            "tax_amount": 0,
            "total_amount": 480,
            "zero_tax_amount": 480,
            "except_tax_amount": 0,
            "sum_cash_amount": 480,
            "sum_chq_amount": 0,
            "sum_credit_amount": 0,
            "sum_bank_amount": 0,
            "deposit_inc_tax": 1,
            "sum_of_deposit_1": 0,
            "sum_of_deposit_2": 0,
            "sum_of_w_tax": 0,
            "net_debt_amount": 480,
            "home_amount": 480,
            "other_income": 0,
            "other_expense": 0,
            "excess_amount_1": 0,
            "excess_amount_2": 0,
            "bill_balance": 0,
            "currency_code": "",
            "exchange_rate": 1,
            "gl_format": "B01",
            "is_cancel": 0,
            "is_complete_save": 1,
            "allocate_code": "",
            "project_code": "",
            "recur_name": "",
            "confirm_code": "",
            "confirm_date_time": "",
            "cancel_code": "",
            "cancel_date_time": "",
            "is_condition_send": 0,
            "pay_bill_amount": 0,
            "so_ref_no": "SO601110-0002",
            "holding_status": 0,
            "pos_status": 0,
            "credit_base_amount": 0,
            "user_code": "",
            "shiftcode": "",
            "cashier_code": "",
            "shift_no": "",
            "machine_no": "",
            "machine_code": "",
            "bill_time": "",
            "coupong_amount": 0,
            "change_amount": 0,
            "charge_amount": 0,
            "grand_total": 0,
            "credit_type": "",
            "cofirm_no": "",
            "credit_no": "",
            "credit_due_date": "1900-01-01T00:00:00Z",
            "bank_code": "",
            "bank_branch_code": "",
            "bank_ref_no": "",
            "trans_bank_date": "",
            "ref_date": "",
            "subs": [
                {
                    "my_type": 4,
                    "item_code": "S20033",
                    "my_description": "",
                    "item_name": "อินเนอร์ 9x200 มิล",
                    "wh_code": "01",
                    "shelf_code": "01",
                    "cn_qty": 60,
                    "qty": 60,
                    "price": 8,
                    "discount_word": "",
                    "discount_amount": 0,
                    "amount": 480,
                    "net_amount": 480,
                    "home_amount": 480,
                    "sum_of_cost": 168.6,
                    "balance_amount": 480,
                    "unit_code": "ตัว",
                    "so_ref_no": "SO601110-0002",
                    "po_ref_no": "",
                    "line_number": 0,
                    "ref_line_number": 0,
                    "is_cancel": 0,
                    "bar_code": "",
                    "posstatus": 0,
                    "is_condition_send": 0,
                    "averagecost": 2.81,
                    "lot_number": "",
                    "stock_type": 0,
                    "packing_rate_1": 1,
                    "packing_rate_2": 1
                }
            ],
            "deps": null,
            "cdcs": null,
            "chqs": null
        }
    ]
}
```

## ****************************************************************************************
## 2.BCArDeposit รับเงินมัดจำ
### Model
```
type ArDeposit struct {
	RowOrder        int                  `json:"row_order" db:"RowOrder"`
	DocNo           string               `json:"doc_no" db:"DocNo"`
	DocDate         string               `json:"doc_date" db:"DocDate"`
	TaxType         int                  `json:"tax_type" db:"TaxType"`
	Source          int                  `json:"source" db:"Source"`
	SaveFrom        int                  `json:"save_from" db:"SaveFrom"`
	OutPutTax
	Customer
	SaleMan
	DepartCode      string               `json:"depart_code" db:"DepartCode"`
	CreditDay       int                  `json:"credit_day" db:"CreditDay"`
	DueDate         string               `json:"due_date" db:"DueDate"`
	TaxRate         float64              `json:"tax_rate" db:"TaxRate"`
	IsConfirm       int                  `json:"is_confirm" db:"IsConfirm"`
	MyDescription   string               `json:"my_description" db:"MyDescription"`
	BeforeTaxAmount float64              `json:"before_tax_amount" db:"BeforeTaxAmount"`
	TaxAmount       float64              `json:"tax_amount" db:"TaxAmount"`
	TotalAmount     float64              `json:"total_amount" db:"TotalAmount"`
	SumOfWTax       float64              `json:"sum_of_w_tax" db:"SumOfWTax"`
	NetAmount       float64              `json:"net_amount" db:"NetAmount"`
	BillBalance     float64              `json:"bill_balance" db:"BillBalance"`
	OtherIncome     float64              `json:"other_income" db:"OtherIncome"`
	OtherExpense    float64              `json:"other_expense" db:"OtherExpense"`
	ExcessAmount1   float64              `json:"excess_amount_1" db:"ExcessAmount1"`
	ExcessAmount2   float64              `json:"excess_amount_2" db:"ExcessAmount2"`
	ChargeAmount    float64              `json:"charge_amount" db:"ChargeAmount"`
	ChangeAmount    float64              `json:"change_amount" db:"ChangeAmount"`
	RefNo           string               `json:"ref_no" db:"RefNo"`
	CurrencyCode    string               `json:"currency_code" db:"CurrencyCode"`
	ExchangeRate    float64              `json:"exchange_rate" db:"ExchangeRate"`
	SumCashAmount   float64              `json:"sum_cash_amount" db:"SumCashAmount"`
	SumChqAmount    float64              `json:"sum_chq_amount" db:"SumChqAmount"`
	SumCreditAmount float64              `json:"sum_credit_amount" db:"SumCreditAmount"`
	SumBankAmount   float64              `json:"sum_bank_amount" db:"SumBankAmount"`
	GLFormat        string               `json:"gl_format" db:"GLFormat"`
	GLStartPosting  int                  `json:"gl_start_posting" db:"GLStartPosting"`
	IsPostGL        int                  `json:"is_post_gl" db:"IsPostGL"`
	IsCancel        int                  `json:"is_cancel" db:"IsCancel"`
	IsReturnMoney   int                  `json:"is_return_money" db:"IsReturnMoney"`
	AllocateCode    string               `json:"allocate_code" db:"AllocateCode"`
	ProjectCode     string               `json:"project_code" db:"ProjectCode"`
	BillGroup       string               `json:"bill_group" db:"BillGroup"`
	RecurName       string               `json:"recur_name" db:"RecurName"`
	ConfirmCode     string               `json:"confirm_code" db:"ConfirmCode"`
	ConfirmDateTime string               `json:"confirm_date_time" db:"ConfirmDateTime"`
	CancelCode      string               `json:"cancel_code" db:"CancelCode"`
	CancelDateTime  string               `json:"cancel_date_time" db:"CancelCode"`
	CreatorCode     string               `json:"creator_code" db:"CreatorCode"`
	CreateDateTime  string               `json:"create_date_time" db:"CreateDateTime"`
	LastEditorCode  string               `json:"last_editor_code" db:"LastEditorCode"`
	LastEditDateT   string               `json:"last_edit_date_t" db:"LastEditDateT"`
	UserCode        string               `json:"user_code" db:"UserCode"`
	ListArDepRecMoney
	Cdcs            []*ListDepCreditCard `json:"cdcs"`
	Chqs            []*ListDepChqIn      `json:"chqs"`
}

type Customer struct {
	ArCode string `json:"ar_code" db:"ArCode"`
	ArName string `json:"ar_name" db:"ArName"`
}

type OutPutTax struct {
	TaxNo    string `json:"tax_no" db:"TaxNo"`
	TaxDate  string `json:"tax_date" db:"TaxDate"`
	BookCode string `json:"book_code" db:"BookCode"`
}

type SaleMan struct {
	SaleCode string `json:"sale_code" db:"SaleCode"`
	SaleName string `json:"sale_name" db:"SaleName"`
}

type ListArDepRecMoney struct {
	CreditType     string `json:"credit_type" db:"CreditType"`
	ConfirmNo      string `json:"confirm_no" db:"ConfirmNo"`
	CreditRefNo    string `json:"credit_ref_no" db:"CreditRefNo"`
	BankCode       string `json:"bank_code" db:"BookCode"`
	BankBranchCode string `json:"bank_branch_code" db:"BankBranchCode"`
	BankRefNo      string `json:"bank_ref_no" db:"BankRefNo"`
	TransBankDate  string `json:"trans_bank_date" db:"TransBankDate"`
	RefDate        string `json:"ref_date" db:"RefDate"`
}

type ListDepChqIn struct {
	ChqNumber      string  `json:"chq_number" db:"ChqNumber"`
	BankCode       string  `json:"bank_code" db:"BankCode"`
	BankBranchCode string  `json:"bank_branch_code" db:"BankBranchCode"`
	BookNo         string  `json:"book_no" db:"BookNo"`
	ReceiveDate    string  `json:"receive_date" db:"ReceiveDate"`
	DueDate        string  `json:"due_date" db:"DueDate"`
	Status         int     `json:"status" db:"Status"`
	Amount         float64 `json:"amount" db:"Amount"`
	Balance        float64 `json:"balance" db:"Balance"`
	RefChqRowOrder int     `json:"ref_chq_row_order" db:"RefChqRowOrder"`
	StatusDate     string  `json:"status_date" db:"StatusDate"`
	StatusDocNo    string  `json:"status_doc_no" db:"StatusDocNo"`
}

type ListDepCreditCard struct {
	BankCode       string  `json:"bank_code" db:"BankCode"`
	CreditCardNo   string  `json:"credit_card_no" db:"CreditCardNo"`
	ReceiveDate    string  `json:"receive_date" db:"ReceiveDate"`
	DueDate        string  `json:"due_date" db:"DueDate"`
	BookNo         string  `json:"book_no" db:"BookNo"`
	Status         int     `json:"status" db:"Status"`
	StatusDate     string  `json:"status_date" db:"StatusDate"`
	StatusDocNo    string  `json:"status_doc_no" db:"StatusDocNo"`
	BankBranchCode string  `json:"bank_branch_code" db:"BankBranchCode"`
	Amount         float64 `json:"amount" db:"Amount"`
	MyDescription  string  `json:"my_description" db:"MyDescription"`
	CreditType     string  `json:"credit_type" db:"CreditType"`
	ConfirmNo      string  `json:"confirm_no" db:"ConfirmNo"`
	ChargeAmount   float64 `json:"charge_amount" db:"ChargeAmount"`
}
```
### API
### 2.1.InsertAndEditArDeposit
#### Type POST endpoint = http://localhost:8002/ardeposit
#### Request
```
{
  "doc_no":"AIP-5911-00841",
  "doc_date":"2018/04/06",
  "credit_day":10,
  "tax_type":0,
  "tax_rate":0,
  "ar_code":"อ-3129",
  "sale_code":"56163",
  "total_amount":12000,
  "ref_no":"S01-ROV6104-0001",
  "sum_cash_amount":0,
  "sum_chq_amount":0,
  "sum_credit_amount":0,
  "sum_bank_amount":12000,
  "user_code":"somrod",
  "credit_type":"Master",
  "confirm_no":"1124",
  "credit_ref_no":"6769",
  "bank_code":"BBL",
  "bank_branch_code":"01",
  "bank_ref_no":"123456789",
  "credit_ref_no":"55555"
}
```
Reponse
```
{
    "status": "success",
    "data": {
        "row_order": 0,
        "doc_no": "AIP-5911-00841",
        "doc_date": "2018/04/06",
        "tax_type": 0,
        "source": 7,
        "save_from": 5,
        "tax_no": "AIP-5911-00841",
        "tax_date": "2018/04/06",
        "book_code": "41",
        "ar_code": "อ-3129",
        "ar_name": "",
        "sale_code": "56163",
        "sale_name": "",
        "depart_code": "",
        "credit_day": 10,
        "due_date": "2018-05-07",
        "tax_rate": 7,
        "is_confirm": 0,
        "my_description": "",
        "before_tax_amount": 11160,
        "tax_amount": 840,
        "total_amount": 12000,
        "sum_of_w_tax": 0,
        "net_amount": 12000,
        "bill_balance": 12000,
        "other_income": 0,
        "other_expense": 0,
        "excess_amount_1": 0,
        "excess_amount_2": 0,
        "charge_amount": 0,
        "change_amount": 0,
        "ref_no": "S01-ROV6104-0001",
        "currency_code": "",
        "exchange_rate": 1,
        "sum_cash_amount": 0,
        "sum_chq_amount": 0,
        "sum_credit_amount": 0,
        "sum_bank_amount": 12000,
        "gl_format": "D01",
        "gl_start_posting": 0,
        "is_post_gl": 0,
        "is_cancel": 0,
        "is_return_money": 0,
        "allocate_code": "",
        "project_code": "",
        "bill_group": "",
        "recur_name": "",
        "confirm_code": "",
        "confirm_date_time": "",
        "cancel_code": "",
        "cancel_date_time": "",
        "creator_code": "somrod",
        "create_date_time": "",
        "last_editor_code": "",
        "last_edit_date_t": "",
        "user_code": "somrod",
        "credit_type": "Master",
        "confirm_no": "1124",
        "credit_ref_no": "55555",
        "bank_code": "BBL",
        "bank_branch_code": "01",
        "bank_ref_no": "123456789",
        "trans_bank_date": "2018/04/06",
        "ref_date": "",
        "cdcs": null,
        "chqs": null
    }
}
```
### 2.2.SearchArDepositByDocNo
#### Type GET endpoint = http://localhost:8002/ardeposit?docno=DR6004-0003
#### Response
```
{
    "status": "success",
    "data": {
        "row_order": 55,
        "doc_no": "DR6004-0003",
        "doc_date": "2017-04-29T00:00:00Z",
        "tax_type": 1,
        "source": 0,
        "save_from": 0,
        "tax_no": "DR6004-0003",
        "tax_date": "2017-04-29T00:00:00Z",
        "book_code": "",
        "ar_code": "AR-03799",
        "ar_name": "บริษัท เอ็กเซคคิวทีฟ เรสซิเดนซ์ ดีเวลลอปเม้นท์ จำกัด (สำนักงานใหญ่)",
        "sale_code": "03",
        "sale_name": "สุจิตรา จันทร์พงษ์",
        "depart_code": "",
        "credit_day": 0,
        "due_date": "2017-05-02T00:00:00Z",
        "tax_rate": 7,
        "is_confirm": 0,
        "my_description": "",
        "before_tax_amount": 88650.47,
        "tax_amount": 6205.53,
        "total_amount": 94856,
        "sum_of_w_tax": 0,
        "net_amount": 94856,
        "bill_balance": 94856,
        "other_income": 0,
        "other_expense": 0,
        "excess_amount_1": 0,
        "excess_amount_2": 0,
        "charge_amount": 0,
        "change_amount": 0,
        "ref_no": "",
        "currency_code": "",
        "exchange_rate": 1,
        "sum_cash_amount": 0,
        "sum_chq_amount": 0,
        "sum_credit_amount": 0,
        "sum_bank_amount": 94856,
        "gl_format": "D01",
        "gl_start_posting": 0,
        "is_post_gl": 0,
        "is_cancel": 0,
        "is_return_money": 0,
        "allocate_code": "",
        "project_code": "",
        "bill_group": "",
        "recur_name": "",
        "confirm_code": "",
        "confirm_date_time": "",
        "cancel_code": "",
        "cancel_date_time": "",
        "creator_code": "tawon",
        "create_date_time": "2017-05-02T08:51:50Z",
        "last_editor_code": "",
        "last_edit_date_t": "",
        "user_code": "",
        "credit_type": "",
        "confirm_no": "",
        "credit_ref_no": "",
        "bank_code": "03",
        "bank_branch_code": "",
        "bank_ref_no": "",
        "trans_bank_date": "",
        "ref_date": "",
        "cdcs": null,
        "chqs": null
    }
}
```
### 2.3.SearchArDepositByKeyword
#### Type GET endpoint = http://localhost:8002/ardeposits?keyword=AIP
#### Response
```
{
    "status": "success",
    "data": [
        {
            "row_order": 111,
            "doc_no": "AIP-5911-00841",
            "doc_date": "2018-04-06T00:00:00Z",
            "tax_type": 0,
            "source": 0,
            "save_from": 0,
            "tax_no": "AIP-5911-00841",
            "tax_date": "2018-04-06T00:00:00Z",
            "book_code": "",
            "ar_code": "อ-3129",
            "ar_name": "",
            "sale_code": "56163",
            "sale_name": "",
            "depart_code": "",
            "credit_day": 10,
            "due_date": "2018-05-07T00:00:00Z",
            "tax_rate": 7,
            "is_confirm": 0,
            "my_description": "",
            "before_tax_amount": 11160,
            "tax_amount": 840,
            "total_amount": 12000,
            "sum_of_w_tax": 0,
            "net_amount": 12000,
            "bill_balance": 12000,
            "other_income": 0,
            "other_expense": 0,
            "excess_amount_1": 0,
            "excess_amount_2": 0,
            "charge_amount": 0,
            "change_amount": 0,
            "ref_no": "S01-ROV6104-0001",
            "currency_code": "",
            "exchange_rate": 1,
            "sum_cash_amount": 0,
            "sum_chq_amount": 0,
            "sum_credit_amount": 0,
            "sum_bank_amount": 12000,
            "gl_format": "D01",
            "gl_start_posting": 0,
            "is_post_gl": 0,
            "is_cancel": 0,
            "is_return_money": 0,
            "allocate_code": "",
            "project_code": "",
            "bill_group": "",
            "recur_name": "",
            "confirm_code": "",
            "confirm_date_time": "",
            "cancel_code": "",
            "cancel_date_time": "",
            "creator_code": "somrod",
            "create_date_time": "2018-04-27T11:25:52.14Z",
            "last_editor_code": "",
            "last_edit_date_t": "",
            "user_code": "",
            "credit_type": "",
            "confirm_no": "",
            "credit_ref_no": "",
            "bank_code": "41",
            "bank_branch_code": "",
            "bank_ref_no": "",
            "trans_bank_date": "",
            "ref_date": "",
            "cdcs": null,
            "chqs": null
        }
    ]
}
```

## ****************************************************************************************
## 3.BCArDepositSpecial รับเงินมัดจำล่วงหน้า
### Model
```
type ArDepositSpecial struct {
	SaveFrom        int                    `json:"save_from" db"SaveFrom"`
	DocNo           string                 `json:"doc_no" db:"DocNo"`
	DocDate         string                 `json:"doc_date" db:"DocDate"`
	ArCode          string                 `json:"ar_code" db:"ArCode"`
	DpsCustomer
	DpsSaleMan
	Source          int                    `json:"source" db:"Source"`
	CreatorCode     string                 `json:"creator_code" db:"CreatorCode"`
	CreateDateTime  string                 `json:"create_date_time" db:"CreateDateTime"`
	LastEditorCode  string                 `json:"last_editor_code" db:"LastEditorCode"`
	LastEditDateT   string                 `json:"last_edit_date_t" db:"LastEditDateT"`
	DepartCode      string                 `json:"depart_code"  db:"DepartCode"`
	IsConfirm       int                    `json:"is_confirm" db:"IsConfirm"`
	CreditDay       int                    `json:"credit_day" db:"CreditDay"`
	DueDate         string                 `json:"due_date" db:"DueDate"`
	MyDescription   string                 `json:"my_description" db:"MyDescription"`
	TotalAmount     float64                `json:"total_amount" db:"TotalAmount"`
	SumOfWTax       float64                `json:"sum_of_w_tax" db:"SumOfWTax"`
	BeforeTaxAmount float64                `json:"before_tax_amount" db:"BeforeTaxAmount"`
	NetAmount       float64                `json:"net_amount" db:"NetAmount"`
	BillBalance     float64                `json:"bill_balance" db:"BillBalance"`
	ExcessAmount1   float64                `json:"excess_amount_1" db:"ExcessAmount1"`
	ExcessAmount2   float64                `json:"excess_amount_2" db:"ExcessAmount2"`
	ChargeAmount    float64                `json:"charge_amount" db:"ChargeAmount"`
	ChangeAmount    float64                `json:"change_amount" db:"ChangeAmount"`
	OtherIncome     float64                `json:"other_income" db:"OtherIncome"`
	OtherExpense    float64                `json:"other_expense" db:"OtherExpense"`
	RefNo           string                 `json:"ref_no" db:"RefNo"`
	CurrencyCode    string                 `json:"currency_code" db:"CurrencyCode"`
	ExchangeRate    float64                `json:"exchange_rate" db:"ExchangeRate"`
	SumCashAmount   float64                `json:"sum_cash_amount" db:"SumCashAmount"`
	SumChqAmount    float64                `json:"sum_chq_amount" db:"SumChqAmount"`
	SumCreditAmount float64                `json:"sum_credit_amount" db:"SumCreditAmount"`
	SumBankAmount   float64                `json:"sum_bank_amount" db:"SumBankAmount"`
	PettyCashAmount float64                `json:"petty_cash_amount" db:"PettyCashAmount"`
	GLFormat        string                 `json:"gl_format" db:"GLFormat"`
	IsCancel        int                    `json:"is_cancel" db:"IsCancel"`
	IsReturnMoney   int                    `json:"is_return_money" db:"IsReturnMoney"`
	AllocateCode    string                 `json:"allocate_code" db:"AllocateCode"`
	ProjectCode     string                 `json:"project_code" db:"ProjectCode"`
	BillGroup       string                 `json:"bill_group" db:"BillGroup"`
	RecurName       string                 `json:"recur_name" db:"RecurName"`
	ConfirmCode     string                 `json:"confirm_code" db:"ConfirmCode"`
	ConfirmDateTime string                 `json:"confirm_date_time" db:"ConfirmDateTime"`
	CancelCode      string                 `json:"cancel_code" db:"CancelCode"`
	CancelDateTime  string                 `json:"cancel_date_time" db:"CancelDateTime"`
	UserCode        string                 `json:"user_code" db:"UserCode"`
	ArDpsOutPutTax
	ListArDpsRecMoney
	Cdcs            []*ListArDpsCreditCard `json:"cdcs"`
	Chqs            []*ListArDpsChqIn      `json:"chqs"`
}

type DpsCustomer struct {
	ArCode string `json:"ar_code" db:"ArCode"`
	ArName string `json:"ar_name" db:"ArName"`
}

type DpsSaleMan struct {
	SaleCode string `json:"sale_code" db:"SaleCode"`
	SaleName string `json:"sale_name" db:"SaleName"`
}

type ArDpsOutPutTax struct {
	TaxNo    string `json:"tax_no" db:"TaxNo"`
	TaxDate  string `json:"tax_date" db:"TaxDate"`
	BookCode string `json:"book_code" db:"BookCode"`
}

type ListArDpsRecMoney struct {
	CreditType     string `json:"credit_type" db:"CreditType"`
	ConfirmNo      string `json:"confirm_no" db:"ConfirmNo"`
	CreditRefNo    string `json:"credit_ref_no" db:"CreditRefNo"`
	BankCode       string `json:"bank_code" db:"BookCode"`
	BankBranchCode string `json:"bank_branch_code" db:"BankBranchCode"`
	BankRefNo      string `json:"bank_ref_no" db:"BankRefNo"`
	TransBankDate  string `json:"trans_bank_date" db:"TransBankDate"`
	RefDate        string `json:"ref_date" db:"RefDate"`
}

type ListArDpsChqIn struct {
	ChqNumber      string  `json:"chq_number" db:"ChqNumber"`
	BankCode       string  `json:"bank_code" db:"BankCode"`
	BankBranchCode string  `json:"bank_branch_code" db:"BankBranchCode"`
	BookNo         string  `json:"book_no" db:"BookNo"`
	ReceiveDate    string  `json:"receive_date" db:"ReceiveDate"`
	DueDate        string  `json:"due_date" db:"DueDate"`
	Status         int     `json:"status" db:"Status"`
	Amount         float64 `json:"amount" db:"Amount"`
	Balance        float64 `json:"balance" db:"Balance"`
	RefChqRowOrder int     `json:"ref_chq_row_order" db:"RefChqRowOrder"`
	StatusDate     string  `json:"status_date" db:"StatusDate"`
	StatusDocNo    string  `json:"status_doc_no" db:"StatusDocNo"`
}

type ListArDpsCreditCard struct {
	BankCode       string  `json:"bank_code" db:"BankCode"`
	CreditCardNo   string  `json:"credit_card_no" db:"CreditCardNo"`
	ReceiveDate    string  `json:"receive_date" db:"ReceiveDate"`
	DueDate        string  `json:"due_date" db:"DueDate"`
	BookNo         string  `json:"book_no" db:"BookNo"`
	Status         int     `json:"status" db:"Status"`
	StatusDate     string  `json:"status_date" db:"StatusDate"`
	StatusDocNo    string  `json:"status_doc_no" db:"StatusDocNo"`
	BankBranchCode string  `json:"bank_branch_code" db:"BankBranchCode"`
	Amount         float64 `json:"amount" db:"Amount"`
	MyDescription  string  `json:"my_description" db:"MyDescription"`
	CreditType     string  `json:"credit_type" db:"CreditType"`
	ConfirmNo      string  `json:"confirm_no" db:"ConfirmNo"`
	ChargeAmount   float64 `json:"charge_amount" db:"ChargeAmount"`
}
```
### API
### 3.1.InsertAndEditArDepositSpecial
#### Type POST endpoint = http://localhost:8002/ardepositspecial
#### Request
```
{
  "doc_no":"DPS-5911-00841",
  "doc_date":"2018/04/06",
  "credit_day":10,
  "tax_type":0,
  "tax_rate":0,
  "ar_code":"อ-3129",
  "sale_code":"56163",
  "total_amount":12000,
  "ref_no":"S01-ROV6104-0001",
  "sum_cash_amount":0,
  "sum_chq_amount":0,
  "sum_credit_amount":0,
  "sum_bank_amount":12000,
  "user_code":"somrod",
  "credit_type":"Master",
  "confirm_no":"1124",
  "credit_ref_no":"6769",
  "bank_code":"BBL",
  "bank_branch_code":"01",
  "bank_ref_no":"123456789",
  "credit_ref_no":"55555"
}
```
Response
```
{
    "status": "success",
    "data": {
        "save_from": 5,
        "doc_no": "DPS-5911-00841",
        "doc_date": "2018/04/06",
        "ar_code": "อ-3129",
        "ar_name": "",
        "sale_code": "56163",
        "sale_name": "",
        "source": 7,
        "creator_code": "somrod",
        "create_date_time": "",
        "last_editor_code": "",
        "last_edit_date_t": "",
        "depart_code": "",
        "is_confirm": 0,
        "credit_day": 10,
        "due_date": "2018-05-07",
        "my_description": "",
        "total_amount": 12000,
        "sum_of_w_tax": 0,
        "before_tax_amount": 12000,
        "net_amount": 12000,
        "bill_balance": 12000,
        "excess_amount_1": 0,
        "excess_amount_2": 0,
        "charge_amount": 0,
        "change_amount": 0,
        "other_income": 0,
        "other_expense": 0,
        "ref_no": "S01-ROV6104-0001",
        "currency_code": "",
        "exchange_rate": 1,
        "sum_cash_amount": 0,
        "sum_chq_amount": 0,
        "sum_credit_amount": 0,
        "sum_bank_amount": 12000,
        "petty_cash_amount": 0,
        "gl_format": "D01",
        "is_cancel": 0,
        "is_return_money": 0,
        "allocate_code": "",
        "project_code": "",
        "bill_group": "",
        "recur_name": "",
        "confirm_code": "",
        "confirm_date_time": "",
        "cancel_code": "",
        "cancel_date_time": "",
        "user_code": "somrod",
        "tax_no": "",
        "tax_date": "",
        "book_code": "41",
        "credit_type": "Master",
        "confirm_no": "1124",
        "credit_ref_no": "55555",
        "bank_code": "BBL",
        "bank_branch_code": "01",
        "bank_ref_no": "123456789",
        "trans_bank_date": "2018/04/06",
        "ref_date": "",
        "cdcs": null,
        "chqs": null
    }
}
```
### 3.2.SearchArDepositByDocNo
#### Type GET endpoint = http://localhost:8002/ardepositspecial?docno=DP600105-0005
#### Response
```
{
    "status": "success",
    "data": {
        "save_from": 0,
        "doc_no": "DP600105-0005",
        "doc_date": "2017-01-05T00:00:00Z",
        "ar_code": "",
        "ar_name": "นายศรีทน  ถาคำติ๊บ",
        "sale_code": "01",
        "sale_name": "ชนิดาพร เดชอุบ",
        "source": 0,
        "creator_code": "kae",
        "create_date_time": "2017-01-05T00:00:00Z",
        "last_editor_code": "",
        "last_edit_date_t": "1900-01-01T00:00:00Z",
        "depart_code": "SALE",
        "is_confirm": 1,
        "credit_day": 0,
        "due_date": "2017-01-10T00:00:00Z",
        "my_description": "",
        "total_amount": 10000,
        "sum_of_w_tax": 0,
        "before_tax_amount": 10000,
        "net_amount": 10000,
        "bill_balance": 0,
        "excess_amount_1": 0,
        "excess_amount_2": 0,
        "charge_amount": 0,
        "change_amount": 0,
        "other_income": 0,
        "other_expense": 0,
        "ref_no": "IS600105-0005",
        "currency_code": "",
        "exchange_rate": 1,
        "sum_cash_amount": 10000,
        "sum_chq_amount": 0,
        "sum_credit_amount": 0,
        "sum_bank_amount": 0,
        "petty_cash_amount": 0,
        "gl_format": "D01-1",
        "is_cancel": 0,
        "is_return_money": 0,
        "allocate_code": "",
        "project_code": "โครงการ",
        "bill_group": "",
        "recur_name": "",
        "confirm_code": "",
        "confirm_date_time": "1900-01-01T00:00:00Z",
        "cancel_code": "",
        "cancel_date_time": "1900-01-01T00:00:00Z",
        "user_code": "",
        "tax_no": "",
        "tax_date": "",
        "book_code": "",
        "credit_type": "",
        "confirm_no": "",
        "credit_ref_no": "",
        "bank_code": "",
        "bank_branch_code": "",
        "bank_ref_no": "",
        "trans_bank_date": "",
        "ref_date": "",
        "cdcs": null,
        "chqs": null
    }
}
```
### 3.3.SearchArDepositByKeyword
#### Type GET endpoint = http://localhost:8002/ardepositspecials?keyword=DM600916
#### Response
```
{
    "status": "success",
    "data": [
        {
            "save_from": 0,
            "doc_no": "DM600916-0001",
            "doc_date": "2017-09-16T00:00:00Z",
            "ar_code": "",
            "ar_name": "บริษัทสยามเทค ยูไนเต็ด จำกัด (สำนักงานใหญ่)",
            "sale_code": "03",
            "sale_name": "สุจิตรา จันทร์พงษ์",
            "source": 0,
            "creator_code": "sale",
            "create_date_time": "2017-09-16T13:11:08Z",
            "last_editor_code": "aom",
            "last_edit_date_t": "2017-09-16T13:19:50Z",
            "depart_code": "",
            "is_confirm": 1,
            "credit_day": 0,
            "due_date": "2017-09-16T00:00:00Z",
            "my_description": "รับเงินมัดจำ",
            "total_amount": 8920,
            "sum_of_w_tax": 0,
            "before_tax_amount": 8920,
            "net_amount": 8920,
            "bill_balance": 0,
            "excess_amount_1": 0,
            "excess_amount_2": 0,
            "charge_amount": 0,
            "change_amount": 0,
            "other_income": 0,
            "other_expense": 0,
            "ref_no": "",
            "currency_code": "",
            "exchange_rate": 1,
            "sum_cash_amount": 8920,
            "sum_chq_amount": 0,
            "sum_credit_amount": 0,
            "sum_bank_amount": 0,
            "petty_cash_amount": 0,
            "gl_format": "D01-1",
            "is_cancel": 0,
            "is_return_money": 0,
            "allocate_code": "",
            "project_code": "",
            "bill_group": "",
            "recur_name": "",
            "confirm_code": "",
            "confirm_date_time": "1900-01-01T00:00:00Z",
            "cancel_code": "",
            "cancel_date_time": "1900-01-01T00:00:00Z",
            "user_code": "",
            "tax_no": "",
            "tax_date": "",
            "book_code": "",
            "credit_type": "",
            "confirm_no": "",
            "credit_ref_no": "",
            "bank_code": "",
            "bank_branch_code": "",
            "bank_ref_no": "",
            "trans_bank_date": "",
            "ref_date": "",
            "cdcs": null,
            "chqs": null
        },
        {
            "save_from": 0,
            "doc_no": "DM600916-0002",
            "doc_date": "2017-09-16T00:00:00Z",
            "ar_code": "",
            "ar_name": "นายอนุวัฒน์ คงวุฒิ",
            "sale_code": "03",
            "sale_name": "สุจิตรา จันทร์พงษ์",
            "source": 0,
            "creator_code": "tawon",
            "create_date_time": "2017-09-16T16:37:47Z",
            "last_editor_code": "",
            "last_edit_date_t": "1900-01-01T00:00:00Z",
            "depart_code": "",
            "is_confirm": 1,
            "credit_day": 0,
            "due_date": "2017-09-16T00:00:00Z",
            "my_description": "",
            "total_amount": 11440,
            "sum_of_w_tax": 0,
            "before_tax_amount": 11440,
            "net_amount": 11440,
            "bill_balance": 0,
            "excess_amount_1": 0,
            "excess_amount_2": 0,
            "charge_amount": 0,
            "change_amount": 0,
            "other_income": 0,
            "other_expense": 0,
            "ref_no": "",
            "currency_code": "",
            "exchange_rate": 1,
            "sum_cash_amount": 11440,
            "sum_chq_amount": 0,
            "sum_credit_amount": 0,
            "sum_bank_amount": 0,
            "petty_cash_amount": 0,
            "gl_format": "D01-1",
            "is_cancel": 0,
            "is_return_money": 0,
            "allocate_code": "",
            "project_code": "",
            "bill_group": "",
            "recur_name": "",
            "confirm_code": "",
            "confirm_date_time": "1900-01-01T00:00:00Z",
            "cancel_code": "",
            "cancel_date_time": "1900-01-01T00:00:00Z",
            "user_code": "",
            "tax_no": "",
            "tax_date": "",
            "book_code": "",
            "credit_type": "",
            "confirm_no": "",
            "credit_ref_no": "",
            "bank_code": "",
            "bank_branch_code": "",
            "bank_ref_no": "",
            "trans_bank_date": "",
            "ref_date": "",
            "cdcs": null,
            "chqs": null
        },
        {
            "save_from": 0,
            "doc_no": "DM600916-0003",
            "doc_date": "2017-09-16T00:00:00Z",
            "ar_code": "",
            "ar_name": "นายไกรสร สิงคะมาลา",
            "sale_code": "03",
            "sale_name": "สุจิตรา จันทร์พงษ์",
            "source": 0,
            "creator_code": "tawon",
            "create_date_time": "2017-09-16T16:39:27Z",
            "last_editor_code": "",
            "last_edit_date_t": "1900-01-01T00:00:00Z",
            "depart_code": "",
            "is_confirm": 1,
            "credit_day": 0,
            "due_date": "2017-09-16T00:00:00Z",
            "my_description": "",
            "total_amount": 6240,
            "sum_of_w_tax": 0,
            "before_tax_amount": 6240,
            "net_amount": 6240,
            "bill_balance": 0,
            "excess_amount_1": 0,
            "excess_amount_2": 0,
            "charge_amount": 0,
            "change_amount": 0,
            "other_income": 0,
            "other_expense": 0,
            "ref_no": "",
            "currency_code": "",
            "exchange_rate": 1,
            "sum_cash_amount": 0,
            "sum_chq_amount": 0,
            "sum_credit_amount": 0,
            "sum_bank_amount": 6240,
            "petty_cash_amount": 0,
            "gl_format": "D01-1",
            "is_cancel": 0,
            "is_return_money": 0,
            "allocate_code": "",
            "project_code": "",
            "bill_group": "",
            "recur_name": "",
            "confirm_code": "",
            "confirm_date_time": "1900-01-01T00:00:00Z",
            "cancel_code": "",
            "cancel_date_time": "1900-01-01T00:00:00Z",
            "user_code": "",
            "tax_no": "",
            "tax_date": "",
            "book_code": "",
            "credit_type": "",
            "confirm_no": "",
            "credit_ref_no": "",
            "bank_code": "",
            "bank_branch_code": "",
            "bank_ref_no": "",
            "trans_bank_date": "",
            "ref_date": "",
            "cdcs": null,
            "chqs": null
        },
        {
            "save_from": 0,
            "doc_no": "DM600916-0004",
            "doc_date": "2017-09-16T00:00:00Z",
            "ar_code": "",
            "ar_name": "MR.SAI  ALL SEINDA-",
            "sale_code": "01",
            "sale_name": "ชนิดาพร เดชอุบ",
            "source": 0,
            "creator_code": "tawon",
            "create_date_time": "2017-09-16T16:40:02Z",
            "last_editor_code": "",
            "last_edit_date_t": "1900-01-01T00:00:00Z",
            "depart_code": "",
            "is_confirm": 1,
            "credit_day": 0,
            "due_date": "2017-09-16T00:00:00Z",
            "my_description": "",
            "total_amount": 5000,
            "sum_of_w_tax": 0,
            "before_tax_amount": 5000,
            "net_amount": 5000,
            "bill_balance": 0,
            "excess_amount_1": 0,
            "excess_amount_2": 0,
            "charge_amount": 0,
            "change_amount": 0,
            "other_income": 0,
            "other_expense": 0,
            "ref_no": "",
            "currency_code": "",
            "exchange_rate": 1,
            "sum_cash_amount": 5000,
            "sum_chq_amount": 0,
            "sum_credit_amount": 0,
            "sum_bank_amount": 0,
            "petty_cash_amount": 0,
            "gl_format": "D01-1",
            "is_cancel": 0,
            "is_return_money": 0,
            "allocate_code": "",
            "project_code": "",
            "bill_group": "",
            "recur_name": "",
            "confirm_code": "",
            "confirm_date_time": "1900-01-01T00:00:00Z",
            "cancel_code": "",
            "cancel_date_time": "1900-01-01T00:00:00Z",
            "user_code": "",
            "tax_no": "",
            "tax_date": "",
            "book_code": "",
            "credit_type": "",
            "confirm_no": "",
            "credit_ref_no": "",
            "bank_code": "",
            "bank_branch_code": "",
            "bank_ref_no": "",
            "trans_bank_date": "",
            "ref_date": "",
            "cdcs": null,
            "chqs": null
        }
    ]
}
```

## ****************************************************************************************
## 4.BCCreditNote ลดหนี้ขายสินค้า
### Model
```
type CreditNote struct {
	SaveFrom        int                  `json:"save_from" db"SaveFrom"`
	DocNo           string               `json:"doc_no" db:"DocNo"`
	TaxNo           string               `json:"tax_no" db:"TaxNo"`
	TaxDate         string               `json:"tax_date" db:"TaxDate"`
	CreatorCode     string               `json:"creator_code" db:"CreatorCode"`
	CreateDateTime  string               `json:"create_date_time" db:"CreateDateTime"`
	LastEditorCode  string               `json:"last_editor_code" db:"LastEditorCode"`
	LastEditDateT   string               `json:"last_edit_date_t" db:"LastEditDateT"`
	DocDate         string               `json:"doc_date" db:"DocDate"`
	DueDate         string               `json:"due_date" db:"DueDate"`
	TaxType         int                  `json:"tax_type" db:"TaxType"`
	Source          int                  `json:"source" db:"Source"`
	CrdCustomer
	CrdSaleMan
	DepartCode      string               `json:"depart_code" db:"DepartCode"`
	CashierCode     string               `json:"cashier_code" db:"CashierCode"`
	TaxRate         float64              `json:"tax_rate" db:"TaxRate"`
	IsConfirm       int                  `json:"is_confirm" db:"IsConfirm"`
	MyDescription   string               `json:"my_description" db:"MyDescription"`
	SumOfItemAmount float64              `json:"sum_of_item_amount" db:"SumOfItemAmount"`
	SumOldAmount    float64              `json:"sum_old_amount" db:"SumOldAmount"`
	SumTrueAmount   float64              `json:"sum_true_amount" db:"SumTrueAmount"`
	SumofDiffAmount float64              `json:"sumof_diff_amount" db:"SumofDiffAmount"`
	DiscountWord    string               `json:"discount_word" db:"DiscountWord"`
	DiscountAmount  float64              `json:"discount_amount" db:"DiscountAmount"`
	SumofBeforeTax  float64              `json:"sumof_before_tax" db:"SumofBeforeTax"`
	SumOfTaxAmount  float64              `json:"sum_of_tax_amount" db:"SumOfTaxAmount"`
	SumOfTotalTax   float64              `json:"sum_of_total_tax" db:"SumOfTotalTax"`
	SumOfZeroTax    float64              `json:"sum_of_zero_tax" db:"SumOfZeroTax"`
	SumOfExceptTax  float64              `json:"sum_of_except_tax" db:"SumOfExceptTax"`
	SumOfWTax       float64              `json:"sum_of_w_tax" db:"SumOfWTax"`
	NetDebtAmount   float64              `json:"net_debt_amount" db:"NetDebtAmount"`
	BillBalance     float64              `json:"bill_balance" db:"BillBalance"`
	CurrencyCode    string               `json:"currency_code" db:"CurrencyCode"`
	ExchangeRate    float64              `json:"exchange_rate" db:"ExchangeRate"`
	GLFormat        string               `json:"gl_format" db:"GLFormat"`
	IsCancel        int                  `json:"is_cancel" db:"IsCancel"`
	IsCompleteSave  int                  `json:"is_complete_save" db:"IsCompleteSave"`
	ReturnMoney     int                  `json:"return_money" db:"ReturnMoney"`
	ReturnStatus    int                  `json:"return_status" db:"ReturnStatus"`
	ReturnCash      int                  `json:"return_cash" db:"ReturnCash"`
	OtherIncome     float64              `json:"other_income" db:"OtherIncome"`
	OtherExpense    float64              `json:"other_expense" db:"OtherExpense"`
	ExcessAmount1   float64              `json:"excess_amount_1" db:"ExcessAmount1"`
	ExcessAmount2   float64              `json:"excess_amount_2" db:"ExcessAmount2"`
	SumCashAmount   float64              `json:"sum_cash_amount" db:"SumCashAmount"`
	SumChqAmount    float64              `json:"sum_chq_amount" db:"SumChqAmount"`
	SumCreditAmount float64              `json:"sum_credit_amount" db:"SumCreditAmount"`
	SumBankAmount   float64              `json:"sum_bank_amount" db:"SumBankAmount"`
	ChargeAmount    float64              `json:"charge_amount" db:"ChargeAmount"`
	ChangeAmount    float64              `json:"change_amount" db:"ChangeAmount"`
	CauseType       int                  `json:"cause_type" db:"CauseType"`
	PayBillStatus   int                  `json:"pay_bill_status" db:"PayBillStatus"`
	IsCNDeposit     int                  `json:"is_cn_deposit" db:"IsCNDeposit"`
	IsPos           int                  `json:"is_pos" db:"IsPos"`
	PosDocNo        string               `json:"pos_doc_no" db:"PosDocNo"`
	CauseCode       string               `json:"cause_code" db:"CauseCode"`
	AllocateCode    string               `json:"allocate_code" db:"AllocateCode"`
	ProjectCode     string               `json:"project_code" db:"ProjectCode"`
	BillGroup       string               `json:"bill_group" db:"BillGroup"`
	RecurName       string               `json:"recur_name" db:"RecurName"`
	ConfirmCode     string               `json:"confirm_code" db:"ConfirmCode"`
	ConfirmDateTime string               `json:"confirm_date_time" db:"ConfirmDateTime"`
	CancelCode      string               `json:"cancel_code" db:"CancelCode"`
	CancelDateTime  string               `json:"cancel_date_time" db:"CancelDateTime"`
	PayBillAmount   float64              `json:"pay_bill_amount" db:"PayBillAmount"`
	BillTemporary   float64              `json:"bill_temporary" db:"BillTemporary"`
	UserCode        string               `json:"user_code" db:"UserCode"`
	ListCrdRecMoney
	Subs            []*CrdItem           `json:"subs"`
	Cdcs            []*ListCrdCreditCard `json:"cdcs"`
	Chqs            []*ListCrdChqIn      `json:"chqs"`
}

type CrdCustomer struct {
	ArCode string `json:"ar_code" db:"ArCode"`
	ArName string `json:"ar_name" db:"ArName"`
}

type CrdSaleMan struct {
	SaleCode string `json:"sale_code" db:"SaleCode"`
	SaleName string `json:"sale_name" db:"SaleName"`
}

type CrdItem struct {
	MyType         int     `json:"my_type" db:"MyType"`
	ItemCode       string  `json:"item_code" db:"ItemCode"`
	MyDescription  string  `json:"my_description" db:"MyDescription"`
	ItemName       string  `json:"item_name" db:"ItemName"`
	ItemType       int     `json:"item_type" db:"ItemType"`
	WHCode         string  `json:"wh_code" db:"WHCode"`
	ShelfCode      string  `json:"shelf_code" db:"ShelfCode"`
	DiscQty        float64 `json:"disc_qty" db:"DiscQty"`
	TempQty        float64 `json:"temp_qty" db:"TempQty"`
	BillQty        float64 `json:"bill_qty" db:"BillQty"`
	Price          float64 `json:"price" db:"Price"`
	DiscountWord   string  `json:"discount_word" db:"DiscountWord"`
	DiscountAmount float64 `json:"discount_amount" db:"DiscountAmount"`
	Amount         float64 `json:"amount" db:"Amount"`
	NetAmount      float64 `json:"net_amount" db:"NetAmount"`
	HomeAmount     float64 `json:"home_amount" db:"HomeAmount"`
	SumOfCost      float64 `json:"sum_of_cost" db:"SumOfCost"`
	UnitCode       string  `json:"unit_code" db:"UnitCode"`
	InvoiceNo      string  `json:"invoice_no" db:"InvoiceNo"`
	IsPos          int     `json:"is_pos" db:"IsPos"`
	IsCancel       int     `json:"is_cancel" db:"IsCancel"`
	LineNumber     int     `json:"line_number" db:"LineNumber"`
	RefLineNumber  int     `json:"ref_line_number" db:"RefLineNumber"`
	BarCode        string  `json:"bar_code" db:"BarCode"`
	AVERAGECOST    float64 `json:"averagecost" db:"AVERAGECOST"`
	TaxRate        float64 `json:"tax_rate" db:"TaxRate"`
	LotNumber      string  `json:"lot_number" db:"LotNumber"`
	PackingRate1   float64 `json:"packing_rate_1" db:"PackingRate1"`
	PackingRate2   float64 `json:"packing_rate_2" db:"PackingRate2"`
}

type ListCrdRecMoney struct {
	CreditType     string `json:"credit_type" db:"CreditType"`
	ConfirmNo      string `json:"confirm_no" db:"ConfirmNo"`
	CreditRefNo    string `json:"credit_ref_no" db:"CreditRefNo"`
	CreditDueDate  string `json:"credit_due_date" db:"CreditDueDate"`
	BankCode       string `json:"bank_code" db:"BookCode"`
	BankBranchCode string `json:"bank_branch_code" db:"BankBranchCode"`
	BankRefNo      string `json:"bank_ref_no" db:"BankRefNo"`
	TransBankDate  string `json:"trans_bank_date" db:"TransBankDate"`
	RefDate        string `json:"ref_date" db:"RefDate"`
}

type ListCrdChqIn struct {
	ChqNumber      string  `json:"chq_number" db:"ChqNumber"`
	BankCode       string  `json:"bank_code" db:"BankCode"`
	BankBranchCode string  `json:"bank_branch_code" db:"BankBranchCode"`
	BookNo         string  `json:"book_no" db:"BookNo"`
	ReceiveDate    string  `json:"receive_date" db:"ReceiveDate"`
	DueDate        string  `json:"due_date" db:"DueDate"`
	Status         int     `json:"status" db:"Status"`
	Amount         float64 `json:"amount" db:"Amount"`
	Balance        float64 `json:"balance" db:"Balance"`
	RefChqRowOrder int     `json:"ref_chq_row_order" db:"RefChqRowOrder"`
	StatusDate     string  `json:"status_date" db:"StatusDate"`
	StatusDocNo    string  `json:"status_doc_no" db:"StatusDocNo"`
}

type ListCrdCreditCard struct {
	BankCode       string  `json:"bank_code" db:"BankCode"`
	CreditCardNo   string  `json:"credit_card_no" db:"CreditCardNo"`
	ReceiveDate    string  `json:"receive_date" db:"ReceiveDate"`
	DueDate        string  `json:"due_date" db:"DueDate"`
	BookNo         string  `json:"book_no" db:"BookNo"`
	Status         int     `json:"status" db:"Status"`
	StatusDate     string  `json:"status_date" db:"StatusDate"`
	StatusDocNo    string  `json:"status_doc_no" db:"StatusDocNo"`
	BankBranchCode string  `json:"bank_branch_code" db:"BankBranchCode"`
	Amount         float64 `json:"amount" db:"Amount"`
	MyDescription  string  `json:"my_description" db:"MyDescription"`
	CreditType     string  `json:"credit_type" db:"CreditType"`
	ConfirmNo      string  `json:"confirm_no" db:"ConfirmNo"`
	ChargeAmount   float64 `json:"charge_amount" db:"ChargeAmount"`
}
```
### API
### 4.1.InsertAndEditCreditNote
#### Type POST endpoint = http://localhost:8002/creditnote
#### Request
```
{
"doc_no":"S01-RCV6104-0002",
"doc_date":"2018/04/09",
"tax_type":1,
"ar_code": "45040",
"sale_code": "01",
"my_description":"",
"sum_of_item_amount":1000,
"sum_old_amount":1000,
"sum_true_amount":"",
"sumof_diff_amount":"",
"sumof_before_tax":"",
"sum_of_tax_amount":"",
"sum_of_total_tax":70,
"sum_cash_amount":"",
"sum_chq_amount":"",
"sum_credit_amount":"",
"sum_bank_amount":"",
"user_code":"moo",
"subs":[],
"cdcs":[],
"chqs":[]
}
```
Response
```
{
    "status": "success",
    "data": {
        "save_from": 5,
        "doc_no": "S01-RCV6104-0002",
        "tax_no": "S01-RCV6104-0002",
        "tax_date": "2018/04/09",
        "creator_code": "",
        "create_date_time": "",
        "last_editor_code": "",
        "last_edit_date_t": "",
        "doc_date": "2018/04/09",
        "due_date": "",
        "tax_type": 1,
        "source": 7,
        "ar_code": "45040",
        "ar_name": "",
        "sale_code": "01",
        "sale_name": "",
        "depart_code": "",
        "cashier_code": "",
        "tax_rate": 7,
        "is_confirm": 0,
        "my_description": "",
        "sum_of_item_amount": 1000,
        "sum_old_amount": 1000,
        "sum_true_amount": 930,
        "sumof_diff_amount": 0,
        "discount_word": "",
        "discount_amount": 0,
        "sumof_before_tax": 65.42,
        "sum_of_tax_amount": 4.58,
        "sum_of_total_tax": 70,
        "sum_of_zero_tax": 0,
        "sum_of_except_tax": 0,
        "sum_of_w_tax": 0,
        "net_debt_amount": 70,
        "bill_balance": 70,
        "currency_code": "",
        "exchange_rate": 1,
        "gl_format": "B05",
        "is_cancel": 0,
        "is_complete_save": 1,
        "return_money": 0,
        "return_status": 0,
        "return_cash": 0,
        "other_income": 0,
        "other_expense": 0,
        "excess_amount_1": 0,
        "excess_amount_2": 0,
        "sum_cash_amount": 0,
        "sum_chq_amount": 0,
        "sum_credit_amount": 0,
        "sum_bank_amount": 0,
        "charge_amount": 0,
        "change_amount": 0,
        "cause_type": 0,
        "pay_bill_status": 0,
        "is_cn_deposit": 0,
        "is_pos": 0,
        "pos_doc_no": "",
        "cause_code": "",
        "allocate_code": "",
        "project_code": "",
        "bill_group": "",
        "recur_name": "",
        "confirm_code": "",
        "confirm_date_time": "",
        "cancel_code": "",
        "cancel_date_time": "",
        "pay_bill_amount": 70,
        "bill_temporary": 70,
        "user_code": "moo",
        "credit_type": "",
        "confirm_no": "",
        "credit_ref_no": "",
        "credit_due_date": "",
        "bank_code": "",
        "bank_branch_code": "",
        "bank_ref_no": "",
        "trans_bank_date": "",
        "ref_date": "",
        "subs": [],
        "cdcs": [],
        "chqs": []
    }
}
```
### 4.2.SearchCreditNoteByDocNo
#### Type GET endpoint = http://localhost:8002/creditnote?docno=CCN-6001-0001
#### Response
```
{
    "status": "success",
    "data": {
        "save_from": 0,
        "doc_no": "CCN-6001-0001",
        "tax_no": "",
        "tax_date": "1900-01-01T00:00:00Z",
        "creator_code": "jaja2525",
        "create_date_time": "2017-01-05T00:00:00Z",
        "last_editor_code": "jaja2525",
        "last_edit_date_t": "2017-01-05T00:00:00Z",
        "doc_date": "2017-01-04T00:00:00Z",
        "due_date": "2017-01-04T00:00:00Z",
        "tax_type": 0,
        "source": 0,
        "ar_code": "AR-03260",
        "ar_name": "นายสืบสกุล  สุจริตกุล",
        "sale_code": "01",
        "sale_name": "ชนิดาพร เดชอุบ",
        "depart_code": "",
        "cashier_code": "",
        "tax_rate": 7,
        "is_confirm": 0,
        "my_description": "",
        "sum_of_item_amount": 112,
        "sum_old_amount": 112,
        "sum_true_amount": 0,
        "sumof_diff_amount": 0,
        "discount_word": "",
        "discount_amount": 0,
        "sumof_before_tax": 112,
        "sum_of_tax_amount": 0,
        "sum_of_total_tax": 112,
        "sum_of_zero_tax": 0,
        "sum_of_except_tax": 0,
        "sum_of_w_tax": 0,
        "net_debt_amount": 112,
        "bill_balance": 0,
        "currency_code": "",
        "exchange_rate": 1,
        "gl_format": "B05-1",
        "is_cancel": 0,
        "is_complete_save": 1,
        "return_money": 1,
        "return_status": 0,
        "return_cash": 0,
        "other_income": 0,
        "other_expense": 0,
        "excess_amount_1": 0,
        "excess_amount_2": 0,
        "sum_cash_amount": 0,
        "sum_chq_amount": 0,
        "sum_credit_amount": 0,
        "sum_bank_amount": 0,
        "charge_amount": 0,
        "change_amount": 0,
        "cause_type": 0,
        "pay_bill_status": 0,
        "is_cn_deposit": 0,
        "is_pos": 0,
        "pos_doc_no": "",
        "cause_code": "",
        "allocate_code": "",
        "project_code": "",
        "bill_group": "",
        "recur_name": "",
        "confirm_code": "",
        "confirm_date_time": "1900-01-01T00:00:00Z",
        "cancel_code": "",
        "cancel_date_time": "1900-01-01T00:00:00Z",
        "pay_bill_amount": 0,
        "bill_temporary": 0,
        "user_code": "",
        "credit_type": "",
        "confirm_no": "",
        "credit_ref_no": "",
        "credit_due_date": "",
        "bank_code": "",
        "bank_branch_code": "",
        "bank_ref_no": "",
        "trans_bank_date": "",
        "ref_date": "",
        "subs": [
            {
                "my_type": 5,
                "item_code": "REN107",
                "my_description": "มาตรฐาน(ตัว)",
                "item_name": "ยูคลิป",
                "item_type": 0,
                "wh_code": "02",
                "shelf_code": "02",
                "disc_qty": 14,
                "temp_qty": 14,
                "bill_qty": 0,
                "price": 8,
                "discount_word": "",
                "discount_amount": 0,
                "amount": 112,
                "net_amount": 112,
                "home_amount": 112,
                "sum_of_cost": 112,
                "unit_code": "ตัว",
                "invoice_no": ".",
                "is_pos": 0,
                "is_cancel": 0,
                "line_number": 0,
                "ref_line_number": 0,
                "bar_code": "",
                "averagecost": 8,
                "tax_rate": 0,
                "lot_number": "",
                "packing_rate_1": 1,
                "packing_rate_2": 1
            }
        ],
        "cdcs": null,
        "chqs": null
    }
}
```

### 4.2.SearchCreditNoteByKeyword
#### Type GET endpoint = http://localhost:8002/creditnotes?keyword=CCN-6001-000
#### Response
```
{
    "status": "success",
    "data": [
        {
            "save_from": 0,
            "doc_no": "CCN-6001-0001",
            "tax_no": "",
            "tax_date": "1900-01-01T00:00:00Z",
            "creator_code": "jaja2525",
            "create_date_time": "2017-01-05T00:00:00Z",
            "last_editor_code": "jaja2525",
            "last_edit_date_t": "2017-01-05T00:00:00Z",
            "doc_date": "2017-01-04T00:00:00Z",
            "due_date": "2017-01-04T00:00:00Z",
            "tax_type": 0,
            "source": 0,
            "ar_code": "AR-03260",
            "ar_name": "นายสืบสกุล  สุจริตกุล",
            "sale_code": "01",
            "sale_name": "ชนิดาพร เดชอุบ",
            "depart_code": "",
            "cashier_code": "",
            "tax_rate": 7,
            "is_confirm": 0,
            "my_description": "",
            "sum_of_item_amount": 112,
            "sum_old_amount": 112,
            "sum_true_amount": 0,
            "sumof_diff_amount": 0,
            "discount_word": "",
            "discount_amount": 0,
            "sumof_before_tax": 112,
            "sum_of_tax_amount": 0,
            "sum_of_total_tax": 112,
            "sum_of_zero_tax": 0,
            "sum_of_except_tax": 0,
            "sum_of_w_tax": 0,
            "net_debt_amount": 112,
            "bill_balance": 0,
            "currency_code": "",
            "exchange_rate": 1,
            "gl_format": "B05-1",
            "is_cancel": 0,
            "is_complete_save": 1,
            "return_money": 1,
            "return_status": 0,
            "return_cash": 0,
            "other_income": 0,
            "other_expense": 0,
            "excess_amount_1": 0,
            "excess_amount_2": 0,
            "sum_cash_amount": 0,
            "sum_chq_amount": 0,
            "sum_credit_amount": 0,
            "sum_bank_amount": 0,
            "charge_amount": 0,
            "change_amount": 0,
            "cause_type": 0,
            "pay_bill_status": 0,
            "is_cn_deposit": 0,
            "is_pos": 0,
            "pos_doc_no": "",
            "cause_code": "",
            "allocate_code": "",
            "project_code": "",
            "bill_group": "",
            "recur_name": "",
            "confirm_code": "",
            "confirm_date_time": "1900-01-01T00:00:00Z",
            "cancel_code": "",
            "cancel_date_time": "1900-01-01T00:00:00Z",
            "pay_bill_amount": 0,
            "bill_temporary": 0,
            "user_code": "",
            "credit_type": "",
            "confirm_no": "",
            "credit_ref_no": "",
            "credit_due_date": "",
            "bank_code": "",
            "bank_branch_code": "",
            "bank_ref_no": "",
            "trans_bank_date": "",
            "ref_date": "",
            "subs": [
                {
                    "my_type": 5,
                    "item_code": "REN107",
                    "my_description": "มาตรฐาน(ตัว)",
                    "item_name": "ยูคลิป",
                    "item_type": 0,
                    "wh_code": "02",
                    "shelf_code": "02",
                    "disc_qty": 14,
                    "temp_qty": 14,
                    "bill_qty": 0,
                    "price": 8,
                    "discount_word": "",
                    "discount_amount": 0,
                    "amount": 112,
                    "net_amount": 112,
                    "home_amount": 112,
                    "sum_of_cost": 112,
                    "unit_code": "ตัว",
                    "invoice_no": ".",
                    "is_pos": 0,
                    "is_cancel": 0,
                    "line_number": 0,
                    "ref_line_number": 0,
                    "bar_code": "",
                    "averagecost": 8,
                    "tax_rate": 0,
                    "lot_number": "",
                    "packing_rate_1": 1,
                    "packing_rate_2": 1
                }
            ],
            "cdcs": null,
            "chqs": null
        },
        {
            "save_from": 0,
            "doc_no": "CCN-6001-0002",
            "tax_no": "",
            "tax_date": "1900-01-01T00:00:00Z",
            "creator_code": "jaja2525",
            "create_date_time": "2017-01-10T00:00:00Z",
            "last_editor_code": "",
            "last_edit_date_t": "1900-01-01T00:00:00Z",
            "doc_date": "2017-01-10T00:00:00Z",
            "due_date": "2017-01-10T00:00:00Z",
            "tax_type": 0,
            "source": 0,
            "ar_code": "AR-00354",
            "ar_name": "นายเทวิน  ดวงทิพย์",
            "sale_code": "01",
            "sale_name": "ชนิดาพร เดชอุบ",
            "depart_code": "",
            "cashier_code": "",
            "tax_rate": 7,
            "is_confirm": 0,
            "my_description": "",
            "sum_of_item_amount": 2800,
            "sum_old_amount": 2800,
            "sum_true_amount": 0,
            "sumof_diff_amount": 0,
            "discount_word": "",
            "discount_amount": 0,
            "sumof_before_tax": 2800,
            "sum_of_tax_amount": 0,
            "sum_of_total_tax": 2800,
            "sum_of_zero_tax": 0,
            "sum_of_except_tax": 0,
            "sum_of_w_tax": 0,
            "net_debt_amount": 2800,
            "bill_balance": 0,
            "currency_code": "",
            "exchange_rate": 1,
            "gl_format": "B05",
            "is_cancel": 0,
            "is_complete_save": 1,
            "return_money": 1,
            "return_status": 0,
            "return_cash": 0,
            "other_income": 0,
            "other_expense": 0,
            "excess_amount_1": 0,
            "excess_amount_2": 0,
            "sum_cash_amount": 0,
            "sum_chq_amount": 0,
            "sum_credit_amount": 0,
            "sum_bank_amount": 0,
            "charge_amount": 0,
            "change_amount": 0,
            "cause_type": 0,
            "pay_bill_status": 0,
            "is_cn_deposit": 0,
            "is_pos": 0,
            "pos_doc_no": "",
            "cause_code": "",
            "allocate_code": "",
            "project_code": "",
            "bill_group": "",
            "recur_name": "",
            "confirm_code": "",
            "confirm_date_time": "1900-01-01T00:00:00Z",
            "cancel_code": "",
            "cancel_date_time": "1900-01-01T00:00:00Z",
            "pay_bill_amount": 0,
            "bill_temporary": 0,
            "user_code": "",
            "credit_type": "",
            "confirm_no": "",
            "credit_ref_no": "",
            "credit_due_date": "",
            "bank_code": "",
            "bank_branch_code": "",
            "bank_ref_no": "",
            "trans_bank_date": "",
            "ref_date": "",
            "subs": [
                {
                    "my_type": 5,
                    "item_code": "REN143",
                    "my_description": "",
                    "item_name": "ค่าเช่า",
                    "item_type": 0,
                    "wh_code": "",
                    "shelf_code": "",
                    "disc_qty": 1,
                    "temp_qty": 1,
                    "bill_qty": 0,
                    "price": 2800,
                    "discount_word": "",
                    "discount_amount": 0,
                    "amount": 2800,
                    "net_amount": 2800,
                    "home_amount": 2800,
                    "sum_of_cost": 2800,
                    "unit_code": "ครั้ง",
                    "invoice_no": ".",
                    "is_pos": 0,
                    "is_cancel": 0,
                    "line_number": 0,
                    "ref_line_number": 0,
                    "bar_code": "",
                    "averagecost": 2800,
                    "tax_rate": 0,
                    "lot_number": "",
                    "packing_rate_1": 1,
                    "packing_rate_2": 1
                }
            ],
            "cdcs": null,
            "chqs": null
        },
        {
            "save_from": 0,
            "doc_no": "CCN-6001-0003",
            "tax_no": "",
            "tax_date": "1900-01-01T00:00:00Z",
            "creator_code": "jaja2525",
            "create_date_time": "2017-01-18T00:00:00Z",
            "last_editor_code": "jaja2525",
            "last_edit_date_t": "2017-01-18T00:00:00Z",
            "doc_date": "2017-01-16T00:00:00Z",
            "due_date": "2017-01-16T00:00:00Z",
            "tax_type": 0,
            "source": 0,
            "ar_code": "AR-03260",
            "ar_name": "นายสืบสกุล  สุจริตกุล",
            "sale_code": "01",
            "sale_name": "ชนิดาพร เดชอุบ",
            "depart_code": "",
            "cashier_code": "",
            "tax_rate": 7,
            "is_confirm": 0,
            "my_description": "",
            "sum_of_item_amount": 64,
            "sum_old_amount": 64,
            "sum_true_amount": 0,
            "sumof_diff_amount": 0,
            "discount_word": "",
            "discount_amount": 0,
            "sumof_before_tax": 64,
            "sum_of_tax_amount": 0,
            "sum_of_total_tax": 64,
            "sum_of_zero_tax": 0,
            "sum_of_except_tax": 0,
            "sum_of_w_tax": 0,
            "net_debt_amount": 64,
            "bill_balance": 0,
            "currency_code": "",
            "exchange_rate": 1,
            "gl_format": "B05-1",
            "is_cancel": 0,
            "is_complete_save": 1,
            "return_money": 1,
            "return_status": 0,
            "return_cash": 0,
            "other_income": 0,
            "other_expense": 0,
            "excess_amount_1": 0,
            "excess_amount_2": 0,
            "sum_cash_amount": 0,
            "sum_chq_amount": 0,
            "sum_credit_amount": 0,
            "sum_bank_amount": 0,
            "charge_amount": 0,
            "change_amount": 0,
            "cause_type": 0,
            "pay_bill_status": 0,
            "is_cn_deposit": 0,
            "is_pos": 0,
            "pos_doc_no": "",
            "cause_code": "",
            "allocate_code": "",
            "project_code": "",
            "bill_group": "",
            "recur_name": "",
            "confirm_code": "",
            "confirm_date_time": "1900-01-01T00:00:00Z",
            "cancel_code": "",
            "cancel_date_time": "1900-01-01T00:00:00Z",
            "pay_bill_amount": 0,
            "bill_temporary": 0,
            "user_code": "",
            "credit_type": "",
            "confirm_no": "",
            "credit_ref_no": "",
            "credit_due_date": "",
            "bank_code": "",
            "bank_branch_code": "",
            "bank_ref_no": "",
            "trans_bank_date": "",
            "ref_date": "",
            "subs": [
                {
                    "my_type": 5,
                    "item_code": "REN107",
                    "my_description": "มาตรฐาน(ตัว)",
                    "item_name": "ยูคลิป",
                    "item_type": 0,
                    "wh_code": "02",
                    "shelf_code": "02",
                    "disc_qty": 8,
                    "temp_qty": 8,
                    "bill_qty": 0,
                    "price": 8,
                    "discount_word": "",
                    "discount_amount": 0,
                    "amount": 64,
                    "net_amount": 64,
                    "home_amount": 64,
                    "sum_of_cost": 64,
                    "unit_code": "ตัว",
                    "invoice_no": ".",
                    "is_pos": 0,
                    "is_cancel": 0,
                    "line_number": 0,
                    "ref_line_number": 0,
                    "bar_code": "",
                    "averagecost": 8,
                    "tax_rate": 0,
                    "lot_number": "",
                    "packing_rate_1": 1,
                    "packing_rate_2": 1
                }
            ],
            "cdcs": null,
            "chqs": null
        }
    ]
}
```

## ****************************************************************************************
## 5.BCDebitNote1 เพิ่มหนี้ขายสินค้า
### Model
```
type DbtItem struct {
	MyType         int     `json:"my_type" db:"MyType"`
	ItemCode       string  `json:"item_code" db:"ItemCode"`
	ItemType       int     `json:"item_type" db:"ItemType"`
	MyDescription  string  `json:"my_description" db:"MyDescription"`
	ItemName       string  `json:"item_name" db:"ItemName"`
	WHCode         string  `json:"wh_code" db:"WHCode"`
	ShelfCode      string  `json:"shelf_code" db:"ShelfCode"`
	DiscQty        float64 `json:"disc_qty" db:"DiscQty"`
	TempQty        float64 `json:"temp_qty" db:"TempQty"`
	BillQty        float64 `json:"bill_qty" db:"BillQty"`
	Price          float64 `json:"price" db:"Price"`
	DiscountWord   string  `json:"discount_word" db:"DiscountWord"`
	DiscountAmount float64 `json:"discount_amount" db:"DiscountAmount"`
	Amount         float64 `json:"amount" db:"Amount"`
	NetAmount      float64 `json:"net_amount" db:"NetAmount"`
	HomeAmount     float64 `json:"home_amount" db:"HomeAmount"`
	SumOfCost      float64 `json:"sum_of_cost" db:"SumOfCost"`
	UnitCode       string  `json:"unit_code" db:"UnitCode"`
	InvoiceNo      string  `json:"invoice_no" db:"InvoiceNo"`
	IsCancel       int     `json:"is_cancel" db:"IsCancel"`
	LineNumber     int     `json:"line_number" db:"LineNumber"`
	RefLineNumber  int     `json:"ref_line_number" db:"RefLineNumber"`
	BarCode        string  `json:"bar_code" db:"BarCode"`
	AverageCost    float64 `json:"average_cost" db:"AverageCost"`
	LotNumber      string  `json:"lot_number" db:"LotNumber"`
	PackingRate1   float64 `json:"packing_rate_1" db:"PackingRate1"`
	PackingRate2   float64 `json:"packing_rate_2" db:"PackingRate2"`
}

type ListDbtRecMoney struct {
	CreditType     string `json:"credit_type" db:"CreditType"`
	ConfirmNo      string `json:"confirm_no" db:"ConfirmNo"`
	CreditRefNo    string `json:"credit_ref_no" db:"CreditRefNo"`
	CreditDueDate  string `json:"credit_due_date" db:"CreditDueDate"`
	BankCode       string `json:"bank_code" db:"BookCode"`
	BankBranchCode string `json:"bank_branch_code" db:"BankBranchCode"`
	BankRefNo      string `json:"bank_ref_no" db:"BankRefNo"`
	TransBankDate  string `json:"trans_bank_date" db:"TransBankDate"`
	RefDate        string `json:"ref_date" db:"RefDate"`
}

type ListDbtChqIn struct {
	ChqNumber      string  `json:"chq_number" db:"ChqNumber"`
	BankCode       string  `json:"bank_code" db:"BankCode"`
	BankBranchCode string  `json:"bank_branch_code" db:"BankBranchCode"`
	BookNo         string  `json:"book_no" db:"BookNo"`
	ReceiveDate    string  `json:"receive_date" db:"ReceiveDate"`
	DueDate        string  `json:"due_date" db:"DueDate"`
	Status         int     `json:"status" db:"Status"`
	Amount         float64 `json:"amount" db:"Amount"`
	Balance        float64 `json:"balance" db:"Balance"`
	RefChqRowOrder int     `json:"ref_chq_row_order" db:"RefChqRowOrder"`
	StatusDate     string  `json:"status_date" db:"StatusDate"`
	StatusDocNo    string  `json:"status_doc_no" db:"StatusDocNo"`
}

type ListDbtCreditCard struct {
	BankCode       string  `json:"bank_code" db:"BankCode"`
	CreditCardNo   string  `json:"credit_card_no" db:"CreditCardNo"`
	ReceiveDate    string  `json:"receive_date" db:"ReceiveDate"`
	DueDate        string  `json:"due_date" db:"DueDate"`
	BookNo         string  `json:"book_no" db:"BookNo"`
	Status         int     `json:"status" db:"Status"`
	StatusDate     string  `json:"status_date" db:"StatusDate"`
	StatusDocNo    string  `json:"status_doc_no" db:"StatusDocNo"`
	BankBranchCode string  `json:"bank_branch_code" db:"BankBranchCode"`
	Amount         float64 `json:"amount" db:"Amount"`
	MyDescription  string  `json:"my_description" db:"MyDescription"`
	CreditType     string  `json:"credit_type" db:"CreditType"`
	ConfirmNo      string  `json:"confirm_no" db:"ConfirmNo"`
	ChargeAmount   float64 `json:"charge_amount" db:"ChargeAmount"`
}
```

### 5.1.InsertAndEditDebitNote
#### Type POST endpoint = http://localhost:8002/debitnote
#### Request
```
{
"doc_no":"S01-DCV6104-0002",
"doc_date":"2018/04/09",
"tax_type":1,
"ar_code": "45040",
"sale_code": "01",
"my_description":"",
"sum_of_item_amount":1000,
"sum_old_amount":1000,
"sum_true_amount":"",
"sumof_diff_amount":"",
"sumof_before_tax":"",
"sum_of_tax_amount":"",
"sum_of_total_tax":70,
"sum_cash_amount":"",
"sum_chq_amount":"",
"sum_credit_amount":"",
"sum_bank_amount":"",
"user_code":"moo",
"subs":[],
"cdcs":[],
"chqs":[]
}
```
Response
```
{
    "status": "success",
    "data": {
        "save_from": 0,
        "doc_no": "S01-DCV6104-0002",
        "tax_no": "S01-DCV6104-0002",
        "doc_date": "2018/04/09",
        "creator_code": "",
        "create_date_time": "",
        "last_editor_code": "",
        "last_edit_date_t": "",
        "credit_day": 0,
        "due_date": "",
        "tax_type": 1,
        "ar_code": "45040",
        "ar_name": "",
        "sale_code": "01",
        "sale_name": "",
        "depart_code": "",
        "tax_rate": 7,
        "is_confirm": 0,
        "my_description": "",
        "sum_of_item_amount": 1000,
        "sum_old_amount": 1000,
        "sum_true_amount": 930,
        "sumof_diff_amount": 0,
        "sumof_before_tax": 65.42,
        "sum_of_tax_amount": 4.58,
        "sum_of_total_tax": 70,
        "sum_of_except_tax": 0,
        "sum_of_zero_tax": 0,
        "sum_of_w_tax": 0,
        "discount_word": "",
        "discount_amount": 0,
        "net_debt_amount": 70,
        "bill_balance": 70,
        "currency_code": "",
        "exchange_rate": 1,
        "gl_format": "B05",
        "is_cancel": 0,
        "is_complete_save": 1,
        "return_status": 0,
        "cause_type": 0,
        "cause_code": "",
        "pay_bill_status": 0,
        "allocate_code": "",
        "project_code": "",
        "bill_group": "",
        "recur_name": "",
        "confirm_code": "",
        "confirm_date_time": "",
        "cancel_code": "",
        "cancel_date_time": "",
        "pay_bill_amount": 70,
        "bill_temporary": 70,
        "user_code": "moo",
        "credit_type": "",
        "confirm_no": "",
        "credit_ref_no": "",
        "credit_due_date": "",
        "bank_code": "",
        "bank_branch_code": "",
        "bank_ref_no": "",
        "trans_bank_date": "",
        "ref_date": "",
        "subs": [],
        "cdcs": [],
        "chqs": []
    }
}
```

### 5.2.SearchDebitNoteByDocNo
#### Type GET endpoint = http://localhost:8002/debitnote?docno=S01-DCV6104-0002
#### Response
```
{
    "status": "success",
    "data": {
        "save_from": 0,
        "doc_no": "S01-DCV6104-0002",
        "tax_no": "S01-DCV6104-0002",
        "doc_date": "2018-04-09T00:00:00Z",
        "creator_code": "moo",
        "create_date_time": "2018-04-27T15:35:44.097Z",
        "last_editor_code": "",
        "last_edit_date_t": "1900-01-01T00:00:00Z",
        "credit_day": 0,
        "due_date": "1900-01-01T00:00:00Z",
        "tax_type": 1,
        "ar_code": "45040",
        "ar_name": "สมรถ หลักฐาน",
        "sale_code": "01",
        "sale_name": "ชนิดาพร เดชอุบ",
        "depart_code": "",
        "tax_rate": 7,
        "is_confirm": 0,
        "my_description": "",
        "sum_of_item_amount": 1000,
        "sum_old_amount": 1000,
        "sum_true_amount": 930,
        "sumof_diff_amount": 0,
        "sumof_before_tax": 65.42,
        "sum_of_tax_amount": 4.58,
        "sum_of_total_tax": 70,
        "sum_of_except_tax": 0,
        "sum_of_zero_tax": 0,
        "sum_of_w_tax": 0,
        "discount_word": "",
        "discount_amount": 0,
        "net_debt_amount": 70,
        "bill_balance": 70,
        "currency_code": "",
        "exchange_rate": 1,
        "gl_format": "B05",
        "is_cancel": 0,
        "is_complete_save": 1,
        "return_status": 0,
        "cause_type": 0,
        "cause_code": "",
        "pay_bill_status": 0,
        "allocate_code": "",
        "project_code": "",
        "bill_group": "",
        "recur_name": "",
        "confirm_code": "",
        "confirm_date_time": "1900-01-01T00:00:00Z",
        "cancel_code": "",
        "cancel_date_time": "1900-01-01T00:00:00Z",
        "pay_bill_amount": 70,
        "bill_temporary": 70,
        "user_code": "",
        "credit_type": "",
        "confirm_no": "",
        "credit_ref_no": "",
        "credit_due_date": "",
        "bank_code": "",
        "bank_branch_code": "",
        "bank_ref_no": "",
        "trans_bank_date": "",
        "ref_date": "",
        "subs": null,
        "cdcs": null,
        "chqs": null
    }
}
```

### 5.3.SearchDebitNoteByKeyword
#### Type GET endpoint = http://localhost:8002/debitnote?docno=S01-DCV6104-0002
#### Response
```
{
    "status": "success",
    "data": [
        {
            "save_from": 0,
            "doc_no": "S01-DCV6104-0002",
            "tax_no": "S01-DCV6104-0002",
            "doc_date": "2018-04-09T00:00:00Z",
            "creator_code": "moo",
            "create_date_time": "2018-04-27T15:35:44.097Z",
            "last_editor_code": "",
            "last_edit_date_t": "1900-01-01T00:00:00Z",
            "credit_day": 0,
            "due_date": "1900-01-01T00:00:00Z",
            "tax_type": 1,
            "ar_code": "45040",
            "ar_name": "สมรถ หลักฐาน",
            "sale_code": "01",
            "sale_name": "ชนิดาพร เดชอุบ",
            "depart_code": "",
            "tax_rate": 7,
            "is_confirm": 0,
            "my_description": "",
            "sum_of_item_amount": 1000,
            "sum_old_amount": 1000,
            "sum_true_amount": 930,
            "sumof_diff_amount": 0,
            "sumof_before_tax": 65.42,
            "sum_of_tax_amount": 4.58,
            "sum_of_total_tax": 70,
            "sum_of_except_tax": 0,
            "sum_of_zero_tax": 0,
            "sum_of_w_tax": 0,
            "discount_word": "",
            "discount_amount": 0,
            "net_debt_amount": 70,
            "bill_balance": 70,
            "currency_code": "",
            "exchange_rate": 1,
            "gl_format": "B05",
            "is_cancel": 0,
            "is_complete_save": 1,
            "return_status": 0,
            "cause_type": 0,
            "cause_code": "",
            "pay_bill_status": 0,
            "allocate_code": "",
            "project_code": "",
            "bill_group": "",
            "recur_name": "",
            "confirm_code": "",
            "confirm_date_time": "1900-01-01T00:00:00Z",
            "cancel_code": "",
            "cancel_date_time": "1900-01-01T00:00:00Z",
            "pay_bill_amount": 70,
            "bill_temporary": 70,
            "user_code": "",
            "credit_type": "",
            "confirm_no": "",
            "credit_ref_no": "",
            "credit_due_date": "",
            "bank_code": "",
            "bank_branch_code": "",
            "bank_ref_no": "",
            "trans_bank_date": "",
            "ref_date": "",
            "subs": null,
            "cdcs": null,
            "chqs": null
        }
    ]
}
```