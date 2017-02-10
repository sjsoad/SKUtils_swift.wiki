###**DataSource**

In many projects we use UITableView, UICollectionView for displaying some lists of information and each time we are implementing UITableViewDataSource, UICollectionViewDataSource. 

We were looking for simple and fast solution for implementation of those protocols and after some time we came to solution below.
Here we have:

* Required.

* AbstractDataSource.swift - abstract data source that describes required methods.

* ArrayDataSource.swift - default implementation of data source  that uses array.

* ConfigurableCell.swift - protocol that describes required methods of any cell.

* FRCDataSource.swift - default implementation of data source  that uses FRC.

* SectionModel.swift - class that can be used for describing data for table or collection view with array data source.

* TableView - default implementation of FRC/Array data source for UITableView.

* CollectionView - default implementation of FRC/Array data source for UICollectionView.

* View+DataSource - protocols that describing required properties/methods for data sources implementation.

**Example of implementation**

 - View/ViewController class

        class SomeView: UIView, ArrayTableViewProtocol { 
        	    typealias ViewModelType = SomeDataSourceViewModel
        	    var arrayDataVM: ViewModelType? // init view model with array of models
        }

 - ViewModel class

        class SomeViewModel: ArrayTableViewModelProtocol {
        	    typealias ModelType = SomeModel
        	    typealias CellType = SomeCell
    
        	    var arrayData: [ModelType]
        	    var arrayDataSource: TableViewArrayDataSource?

        	    required init(array: [ListModel]) {
        	            	    self.arrayData = array
        	            	    let some = createViewModels(fromModels: array)
        	            	    let sectionModel = SectionModel(withItems: some, header: nil, footer: nil)
        	            	    self.arrayDataSource = TableViewArrayDataSource(sections: [sectionModel],
        	            	            	            	            	    reuseIdentifier: SomeCell.reuseIdentifier)
    }

         }

 - Cell class

    	class SomeCell: UITableViewCell, ConfigurableCell {
		//MARK: - Properties 
		//MARK: - Functions internal 
		func configure<T>(viewModel: T) { }
	}

For better understanding you can check example project.